# MLB 데이터 뷰어

MLB 공식 Stats API로 경기 일정·박스스코어·순위·구단·리그 리더·수상자·선수 커리어를 보는 단일 페이지 앱입니다.

- 앱: <https://2002wdc-jung.github.io/mlb-data-viewer/>
- 설치: Android 크롬에서 주소를 연 뒤 메뉴 → **홈 화면에 추가**(또는 **앱 설치**)를 누르면 주소창 없는 앱으로 설치됩니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체(단일 파일, HTML/CSS/JS 인라인) |
| `manifest.webmanifest` | PWA 매니페스트(이름·아이콘·standalone) |
| `sw.js` | 최소 서비스 워커(설치 조건 충족 + 오프라인 껍데기) |
| `icon-192.png`, `icon-512.png` | 야구공 앱 아이콘 |

데이터 출처: MLB Stats API (`https://statsapi.mlb.com/api/v1`).
