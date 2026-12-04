# Ji Eun Park — personal site

GitHub Pages로 바로 올라가는 정적 사이트입니다. 빌드 과정이 없어서 파일을 고치면 그대로 반영됩니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 첫 화면 (About, Recent) |
| `research.html` | 연구 목록 |
| `cv.html` | 웹용 CV |
| `assets/style.css` | 디자인 (색은 맨 위 `:root` 블록에서 바꿈) |
| `assets/site.js` | 라이트/다크 모드 버튼 |
| `images/profile.jpg` | 프로필 사진 — 직접 추가 (정사각형 권장). 없으면 이니셜 JP가 보임 |
| `files/JiEunPark_CV.pdf` | CV 다운로드 버튼이 여는 파일 — 직접 추가 (전화번호·주소 뺀 공개본) |

## 고치는 법

- 글 수정: GitHub에서 파일을 열고 연필 아이콘 → 수정 → Commit changes. 1~2분 뒤 사이트에 반영됩니다.
- 왼쪽 사진·연락처와 위쪽 메뉴는 세 페이지에 똑같이 들어 있습니다. 바꿀 때는 세 파일 모두 고치세요.
- 링크 추가(LinkedIn, Google Scholar 등): 각 페이지의 `<!-- To add more links ... -->` 주석 안에 예시 줄이 있습니다.
- 연구 항목 추가: `research.html`에서 `<div class="entry"> ... </div>` 한 덩어리를 복사해 붙여넣고 내용만 바꾸면 됩니다.
