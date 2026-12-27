# jam-apps

오재명님의 독립 웹앱 세 개를 GitHub Pages로 제공하는 저장소입니다.

- `/briefing/` — 아침 주요 뉴스 브리핑. `briefing/data/index.json`(날짜 목록)과
  `briefing/data/YYYY-MM-DD.json`(해당 날짜 브리핑)을 읽어 화면을 그립니다.
  날짜 JSON을 추가하고 `index.json`의 `dates`와 `latest`를 고치면 바로 반영됩니다.
- `/recruiting/` — 리크루팅 명단·가이드. 명단은 각 기기의 브라우저(localStorage)에 저장되며
  서버로 전송되지 않습니다.
- `/ddunasa/` — 뜨나 카드(뜨나응 10장·뜨나사 카드). 그림은 기기 브라우저(IndexedDB)에만 저장되며 서버로 가지 않습니다.
- `/crm/` — 고객 관리 노트. 고객 기본정보와 TA·AP·PT/C·PD·RL 5단계 파이프라인을 관리하며,
  자료는 각 기기의 브라우저(localStorage)에 저장되고 JSON 백업/복원을 지원합니다.

배포 주소: https://jaemyoung63-dotcom.github.io/jam-apps/
