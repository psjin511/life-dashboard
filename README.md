# life-dashboard

Jini Office — 개인 생활 대시보드입니다.

- `index.html` — 대시보드 본체 (단일 HTML 파일, 빌드 과정 없음). 파트 6개: 쿠팡 리뷰 · 장바구니 · N페이 · 네이버 블로그 · 루틴·구독 · 리뷰플레이스. 방 지도 핀 6개가 각 파트를 엽니다. (사이트는 비공개 접근 보호 아래 두므로, 다시 불러오기가 로그인 재요구를 부르지 않도록 머리글 새로고침 버튼은 두지 않습니다.)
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

현재 액션 항목: 오늘 마감 1건, 쿠팡 리뷰 1건, 구독 점검 2건, 블로그 1건, N페이 결제 1건, 리뷰플레이스 입금 확인 1건. (장바구니 항목은 실제 장바구니에서 빠져 액션 없음)
