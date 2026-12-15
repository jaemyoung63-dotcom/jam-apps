# jam-apps

오재명님의 독립 웹앱 두 개를 GitHub Pages로 제공하는 저장소입니다.

- `/briefing/` — 아침 주요 뉴스 브리핑. `briefing/data/index.json`(날짜 목록)과
  `briefing/data/YYYY-MM-DD.json`(해당 날짜 브리핑)을 읽어 화면을 그립니다.
  날짜 JSON을 추가하고 `index.json`의 `dates`와 `latest`를 고치면 바로 반영됩니다.
- `/recruiting/` — 리크루팅 명단·가이드. 명단은 각 기기의 브라우저(localStorage)에 저장되며
  서버로 전송되지 않습니다.

배포 주소: https://jaemyoung63-dotcom.github.io/jam-apps/
