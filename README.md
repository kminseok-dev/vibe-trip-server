# VibeTrip — 김민석 담당 파트 정리

> 원본 레포: [Vibe-Trip/vibe-trip-server](https://github.com/Vibe-Trip/vibe-trip-server) · 이 README는 개인 fork에서 내가 맡은 **앨범 도메인과 알림** 기준으로 정리한 문서다.
> SWYP · 2026.03 ~ 2026.05 · 백엔드 3인 · Kotlin 2.2 / Spring Boot 4.0 / JPA + QueryDSL / MySQL / Firebase(FCM)

여행 사진, 여행지, 감정 코멘트를 입력하면 AI가 앨범 제목과 음악을 만들어 주는 감성 아카이빙 앱이다.

## 담당 범위

| 이슈 | 기능 |
|---|---|
| #3 | 앨범 생성 + AI 음악 생성 비동기 파이프라인 |
| #2 | 앨범 목록 조회 (커서 페이징) |
| #41 | 앨범 상세 조회 |
| #4 | 앨범 수정 (동시 수정 처리, 이미지 재업로드 최소화) |
| #5 | 앨범 삭제 |
| #33 | 커버 이미지 GCS 업로드 |
| #9, #76, #80, #82 | 앨범 생성 알림 (FCM) |

PR 16개, 리뷰 37건 반영. 현재 `album/**` + `alarm/**` 코드의 53%가 내 코드(`git blame` 기준).

## API

| Method | Path | 설명 |
|---|---|---|
| POST | `/api/v1/albums` (multipart) | 앨범 생성 → 음악 생성은 비동기 |
| GET | `/api/v1/albums` | 내 앨범 목록 (커서 페이징, 최신순) |
| GET | `/api/v1/albums/{albumId}` | 앨범 상세 |
| PUT | `/api/v1/albums/{albumId}` | 앨범 수정 (음악 재생성 여부 선택) |
| DELETE | `/api/v1/albums/{albumId}` | 앨범 삭제 (소프트 딜리트) |
| GET / DELETE | `/api/v1/alarms`, `/api/v1/alarms/{alarmId}` | 알림 조회 / 삭제 |

## 구조

도메인마다 `presentation / business / implement / dataaccess / domain` 계층을 둔다.
- `business`(Service): 흐름 조율
- `implement`: `AlbumManager`(생성·수정·삭제), `AlbumFinder`(조회), `AlbumCoverImageProcessor`, `*DeletionProcessor`
- `domain`: 순수 객체 + `@JvmInline value class` VO(`Region`, `Comment`, `Title`, `Genre`)가 검증 책임을 가짐
- 연관관계는 `@ManyToOne` 없이 ID·Key를 직접 저장, 삭제는 `status = DELETED` 소프트 딜리트

## 앨범 생성 — AI 파이프라인

```
POST /api/v1/albums (사진 1장, 여행지, 기간, 가사 여부, 보컬 성별, 장르, 코멘트)
  ├─ VO 검증 (여행지·코멘트 길이, 이미지 장수·형식)
  ├─ 커버 이미지 GCS 업로드 → 앨범 저장 → CREATING 알림
  └─ 커밋 후 @Async 음악 생성 요청 (MusicGenerator → Suno API)
        ├─ 성공 → 음악 저장 → COMPLETED 알림 (FCM) → CREATING 알림 삭제
        └─ 실패 → FAILED 알림 (FCM) → CREATING 알림 삭제
```

- `MusicGenerator`(`album/implement/ai/MusicGenerator.kt`)가 `RestClient`로 Suno API에 생성 요청을 보내고, 결과는 콜백 URI로 받음
- 알림은 `@TransactionalEventListener(AFTER_COMMIT)`으로 **DB 커밋 이후에만** 발송
- AI가 만든 제목도 서버에서 `Title` VO로 길이를 검증 (리뷰 반영: "프롬프트로 제한해도 AI는 지키지 않을 수 있다")

## 앨범 수정 — 동시 수정 처리

```kotlin
// AlbumEntity.kt
@Version
var version: Long = 0

// AlbumService.kt
@Retryable(retryFor = [ObjectOptimisticLockingFailureException::class], maxAttempts = 3, backoff = Backoff(delay = 100))
@Transactional
fun updateAlbum(albumId, editAlbum, coverImage, regenerateMusic)
```

- 같은 앨범을 동시에 수정하면 **낙관적 락**(`@Version`)으로 충돌을 감지하고 최대 3회 재시도
- 이미지가 바뀌지 않으면 기존 URL을 재사용하고 업로드를 생략

## 앨범 목록 — 커서 페이징

`CustomAlbumRepositoryImpl`에서 QueryDSL로 `id < cursor` + `limit + 1`건을 조회해 `hasNext`를 판정한다. 개발 중 `ltCursor`가 커서 대신 `limit + 1`을 비교하던 버그를 테스트로 발견해 수정했다.

## 테스트 (내가 작성)

`AlbumServiceTest`, `AlbumDeleteTest`, `AlbumRepositoryTest`, `AlbumAlarmFlowTest`, `AlarmServiceTest`, `FcmSenderTest`, `AlbumFixture` — JUnit5 + MockK

## 트러블슈팅

| 문제 | 해결 |
|---|---|
| 앨범 동시 수정 시 나중 요청이 앞 요청을 덮어씀 (lost update) | `@Version` 낙관적 락 + `@Retryable` |
| 완료·실패 알림이 와도 "생성 중" 알림이 계속 조회됨 | 완료·실패 이벤트 처리 시 CREATING 알림 삭제 |
| 알림 발송 시점이 음악 생성 요청보다 앞섬 | 생성 요청 직후로 발송 시점 이동, CREATING 알림 taskId 제거 |
| 수정 시 커버 이미지가 사라짐 | 이미지 미변경 시 기존 URL 유지 |
| 커서 페이징 오동작 | `ltCursor` 비교 대상 수정 |
| Loki 로그 미수집 | Promtail 엔드포인트 IP 수정 |

## 코드 리뷰에서 배운 것

| 리뷰 | 반영 |
|---|---|
| AI 출력은 신뢰하지 말고 서버에서 검증·후처리 | `Title` VO 추가 |
| 파라미터가 많은 생성기 인터페이스 → 도메인 객체로 묶기 | 요청 객체로 묶음 |
| JPA `findById`는 소프트 딜리트된 행을 거르지 못함 | `status = ACTIVE` 조건 직접 쿼리 |
| 서브쿼리 대신 join으로 쿼리 1회 | 목록 조회 쿼리 수정 |
| 삭제 Processor 분리 vs 의존성 1개 추가 | 구현 비용과 결합도 트레이드오프 논의 (#45) |
