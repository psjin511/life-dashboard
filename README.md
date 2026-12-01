# life-dashboard

Jini Office — 개인 생활 대시보드입니다.

- `index.html` — 대시보드 본체 (단일 HTML 파일, 빌드 과정 없음). 파트 6개: 쿠팡 리뷰 · 장바구니 · N페이 · 네이버 블로그 · 루틴·구독 · 리뷰플레이스. 방 지도 핀 6개가 각 파트를 엽니다. 사이트는 **공개(Public)** 상태이므로 화면에는 이름·장소·계좌·연락처 같은 개인정보를 넣지 않습니다. 머리글 새로고침 버튼은 두지 않습니다.
- Netlify에서 이 저장소를 연결하면 `main` 브랜치에 푸시될 때마다 자동으로 배포됩니다.

## Netlify 연결

1. app.netlify.com 에서 GitHub으로 로그인
2. Add new site → Import an existing project → GitHub
3. 이 저장소(`life-dashboard`)를 선택 → Deploy site

Build command 없음 / Publish directory: `/` (비워두기)

## 완료 체크 · 숨기기 (액션 항목 규칙)

각 항목은 화면에서 바로 처리할 수 있습니다.

- 왼쪽 동그라미: 누르면 **완료** (취소선 + 흐리게 + 초록 체크). 다시 누르면 해제.
- 오른쪽 `×`: 누르면 그 항목을 **숨김** (부드럽게 접히며 사라짐).
- 목록 아래 `완료·숨긴 항목 N개 보기`: 숨기거나 완료한 항목을 다시 보여주고 `되돌리기` / `초기화` 가능.

두 상태는 브라우저 `localStorage`에 저장되어 새로고침·재방문에도 유지됩니다.

- 키: `sejin-room.v1.checked`, `sejin-room.v1.hidden` (문자열 배열)

### 매일 스냅샷을 갱신할 때 (my-day-preparation)

항목에 붙은 `data-item-id` 는 **고정 ID**입니다. 같은 일이면 매일 갱신해도 값을 바꾸지 마세요.
값을 바꾸면 저장된 완료/숨김 상태와의 연결이 끊깁니다. 이번 스냅샷에 없는 ID는 로드할 때 자동으로 정리됩니다.

```html
<div class="row amber" data-item-id="review-dehumidifier" data-count="coupang-review">
  <button class="chk" type="button" aria-checked="false" aria-label="... 완료 체크">…</button>
  <span class="rt"><b>제목</b><span>설명</span></span>
  <span class="rr">오른쪽 값</span>
  <button class="del" type="button" aria-label="... 숨기기">…</button>
</div>
```

- `data-link="같은 일 키"` — 오늘 마감 목록과 파트 카드처럼 **같은 일이 두 곳에 나올 때** 같은 값을 주면 한쪽에서 체크/숨김해도 양쪽이 함께 반영됩니다.
- `data-count="그룹명"` — 그 그룹의 남은 개수를 세어 화면 숫자에 반영합니다. (`due` → "남은 N건", `coupang-review` → "남은 리뷰 N건")
- `data-deadline="today"` — 오늘 마감 배지(`오늘 마감 N건`)에 포함됩니다.

현재 액션 항목: 오늘 마감 3건(GS25 결제·로켓프레시 주문 마감 + 12/2 일정 1건), 쿠팡 리뷰 1건, 구독 점검 2건, 블로그 1건, N페이 결제 1건, 리뷰플레이스 입금 확인 1건. (장바구니 항목은 실제 장바구니에서 빠져 액션 없음)

## 12월 일정 카드 (📅)

`루틴·구독` 파트 맨 위의 `📅 12월 일정` 카드가 한 달 일정을 날짜 칩 + 제목 + 기간으로 보여줍니다.

- 마크업: `<div class="card calcard">` 안의 `.cal` > `.calrow` (`.calday` + `.calbody`). 클래스: `.calrow.today`(오늘) / `.trip`(여행) / `.off`(공휴일).
- D-day 칩(`i.calnow`)은 `data-dday="YYYY-MM-DD"` 만 두면 열 때마다 `D-N` / `D-DAY` 로 계산되고 지난 날짜면 숨겨집니다. 숫자를 직접 적지 마세요.
- **공개 화면용으로 익명화한 일정만 적습니다.** 친구 이름, 동네·도시 이름, 기관 이름 같은 개인 식별 정보는 넣지 않습니다(지인 약속 · 지방 일정 · 기관 방문 일정처럼 중립 표현으로).
- 오늘 날짜의 항목은 `오늘 마감 · 챙길 일` 목록에도 `data-item-id="cal-MMDD-..."` 로 한 번 더 넣습니다. 날짜가 바뀌면 그 항목만 그날 일정으로 교체하고, **지난 날짜의 `cal-*` 항목은 넣지 않습니다**(없는 ID는 로드할 때 정리됨).
- 카드 안에는 액션 항목(`data-item-id`)을 두지 않습니다. 체크·숨김은 위 목록에서만 합니다.

### 매일 스냅샷을 갱신할 때

`.calcard` 블록과 `.calrow` CSS(`/* ============ 12월 일정 ============ */`)는 스냅샷 날짜·숫자와 무관합니다. 통째로 다시 쓰지 말고 그대로 두고, 오늘 마감 목록의 `cal-*` 항목만 그날 일정으로 갈아 주세요.

## 직접 추가한 할 일

`오늘 마감 · 챙길 일` 위의 `할 일 추가` 바에서 사용자가 직접 항목을 넣습니다.

- 입력: 제목(필수 한 줄) + 짧은 메모(선택) + 파트 칩(오늘 / 쿠팡 / 장바구니 / N페이 / 블로그 / 루틴 / 리뷰플레이스). `추가`를 누르면 바로 목록에 붙습니다.
- 저장: 브라우저 `localStorage`의 `sejin-room.v1.customItems` 에 `{ id, title, note, part, createdAt }` 배열로 남습니다. 같은 키가 `sejin-room.v1.checked` / `.hidden` 에도 들어가므로 기존 항목과 똑같이 체크·완료 트레이가 동작합니다.
- 표시: `오늘 할 일` 목록(`#customList`)과, 파트를 고른 항목은 그 파트 카드 안(`내가 추가한 일`)에도 같은 스타일로 나옵니다. 두 곳은 `data-link="custom-<id>"` 로 묶여 있어 한쪽을 체크하면 양쪽이 함께 반영됩니다.
- `×`: 숨김이 아니라 **삭제**입니다. 하단 토스트의 `되돌리기`(5초)로 되살릴 수 있습니다.

### 매일 스냅샷을 갱신할 때

이 기능은 사용자 데이터라서 스냅샷 갱신이 건드리면 안 됩니다. `index.html`을 템플릿으로 통째로 다시 쓰지 말고, 스냅샷 내용만 부분 수정하세요.

- 마크업: `#addToggle` / `#addForm` / `#customSec` / `#customList` 블록
- 스크립트: `/* ---------- 직접 추가한 할 일 ... */` 로 시작하는 모듈과 `collectItems()` 등록 함수
- 저장 키: `sejin-room.v1.customItems` (이 키를 지우거나 초기화하지 않기)
