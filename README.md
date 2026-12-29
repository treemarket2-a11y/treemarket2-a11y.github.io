# 광진팜 · 귀농아지매 다육정원 공식 홈페이지

충남 보령시 남포면 **광진팜(귀농아지매 다육정원 · 또깡이 포도원)** 의 공식 홈페이지입니다.

- 주소: https://treemarket2-a11y.github.io/
- GitHub: https://github.com/treemarket2-a11y/treemarket2-a11y.github.io

## 무엇이 들어 있나요?

- **정원 소개** — 귀농아지매 인사말, 방송(KBS 6시 내고향 · 생생정보 · NBS) & 수상 이력(농촌진흥청 스마트콘텐츠 최우수상)
- **체험 7종** — 공식 블로그(네이버 `treemarket22`)와 방송·기관 후기에서 발췌한 실제 체험 프로그램
- **후기 · 질문** — 실제 기관 후기, 자주 묻는 질문(운영시간 · 오시는 길 · 출장 강의)
- **문의 · SNS** — 전화 예약(010-9999-9749 / 0507-1352-9749), 주소, 인스타그램 · 블로그 · 네이버 플레이스 · 유튜브 · 리틀리 링크

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 홈페이지 본체 (한 페이지, 탭 전환형 · 외부 라이브러리 없음) |
| `favicon.svg` | 탭 아이콘 (다육 화분 로고) |
| `robots.txt` | 검색로봇 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 검색엔진용 사이트맵 |

## 네이버 검색 등록 방법 (네이버 서치어드바이저)

1. https://searchadvisor.naver.com 에 접속해 네이버 아이디로 로그인합니다.
2. **웹마스터 도구 > 사이트 관리 > 사이트 등록**에서 `https://treemarket2-a11y.github.io/` 를 입력하고 등록합니다.
3. **소유확인** 화면에서 **HTML 태그** 방식을 선택하면 `<meta name="naver-site-verification" content="...">` 태그가 나옵니다.
4. 그 태그를 `index.html` 의 `<head>` 안에 있는 `<!-- 네이버 서치어드바이저 소유확인 메타태그 위치 -->` 줄 바로 아래에 붙여넣고 저장한 뒤 GitHub에 올립니다(commit & push).
5. 서치어드바이저로 돌아와 **소유확인** 버튼을 누릅니다.
6. 확인이 끝나면 **요청 > 웹페이지 수집**에서 `https://treemarket2-a11y.github.io/` 를 입력해 수집을 요청합니다. (사이트맵은 `https://treemarket2-a11y.github.io/sitemap.xml` 로 제출할 수 있습니다.)

> 수집 반영까지 보통 며칠이 걸립니다. 네이버에서 "광진팜" 또는 "보령 다육체험"으로 검색했을 때 노출되는지 확인해 보세요.

## 참고

- 전화번호 · 주소 · 체험 내용이 바뀌면 `index.html` 의 해당 문구를 고쳐 commit & push 하면 1~2분 안에 홈페이지에 반영됩니다.
- GitHub Pages 설정: 저장소 **Settings > Pages > Build and deployment** 에서 Source가 `Deploy from a branch` → `main` / `/ (root)` 로 되어 있습니다.
