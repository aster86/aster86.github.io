# 색칠놀이 홈페이지

세 살 아이를 위한 색칠 앱 ‘색칠놀이’의 소개 홈페이지입니다. 주소는 https://aster86.github.io/ 입니다.

| 파일 | 내용 |
|---|---|
| `index.html` | 소개 화면. 크레용을 골라 직접 칠할 수 있습니다 |
| `play/` | 그림을 골라 칠하는 화면. 앱 저장소의 `web/app.html`에서 `site/finish.py`가 만들므로 직접 고치지 않습니다 |
| `privacy/index.html` | 앱의 개인정보 처리방침 |
| `support/index.html` | 도움말과 문의 |
| `saekchil-privacy/` | 옛 주소로 온 사람을 새 주소로 넘깁니다 |
| `pictures/`, `screens/` | 앱의 그림 모음과 화면 |
| `jua.woff2` | 제목 글꼴 주아에서 쓰는 글자만 담은 파일. 사용권은 `jua-OFL.txt`에 있습니다 |

## 고치는 방법

파일을 고쳐 `main`에 올리면 GitHub Pages가 몇 분 안에 홈페이지에 반영합니다.

화면 안의 스타일이나 스크립트를 고쳤거나 제목에 새 글자를 썼다면, 올리기 전에 앱 저장소의 `site/finish.py`를 돌립니다. 허용한 스크립트만 실행되도록 적어 둔 값과 글꼴 파일을 다시 만들어 줍니다.
