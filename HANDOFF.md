# 새 세션 시작용 프롬프트

아래 블록을 새 세션 첫 메시지로 붙여넣으면 됩니다.

```
부산 노선도 작업을 이어서 해줘. 앞으로 한국어로, 시간은 한국시간으로 말해줘.

저장소: SungheeJin1/mapofPusanonlyforMe, 브랜치 claude/magical-franklin-tfvexp
(이 브랜치에서 작업하고 커밋·푸시해줘. README.md와 HANDOFF.md 먼저 읽어줘.)

웹앱(아티팩트): https://claude.ai/artifact/RE5iW5AWKwEKVh2H3FGHMt
- web/index.html + web/map-data.json 을 같은 URL로 다시 게시해서 업데이트해.
  게시할 때 files 는 {"map-data.json": "<web/map-data.json 절대경로>"} 로.
- 수정 요청은 주로 이 아티팩트 댓글로 와. 댓글에 답글 달고, 해결 처리는 내가 할게.

연계된 내 아티팩트(정류장 정보 출처):
- 과외 출퇴근길 https://claude.ai/artifact/CKcUTudZuw55rrebUj5sCA
- DYB 알바 버스 약도 https://claude.ai/artifact/AW6kDhbaxxutPa3r9nwZZB

지금 상태
- 지하철 1·2·3호선, 버스 금정7·77·100-1·80·31·189·10·144·111-1·54
  (54는 엘지아파트→연산교차로 구간만).
- 지도에는 내가 이용하는 정류장만 빨간 점 + 설명 + 정류장 번호(ARS)로 표시.
  목록은 web/index.html 의 COMMUTE. 오른쪽 버튼: 전체 / 정류장(모든 정류장) / 역(지하철역 이름).
- 노선 여러 개 선택 가능(선택한 것만 진하게), 하단 정류장 목록은 위로 쓸면 전체화면,
  아래로 쓸면 축소 → 숨김.
- 정적 지도 busan_map.png/svg 는 처음 6개 노선 버전 그대로.

데이터 흐름 (중요)
- 이 클라우드 세션에서는 overpass-api.de 등 외부 지도 서버가 막혀 있어.
  데이터는 GitHub Actions(.github/workflows/fetch-osm.yml)가 받아서 data/ 에 커밋해.
  scripts/overpass_*.txt, scripts/fetch_bus_stops.py 등을 바꿔 푸시하면 자동 실행되고,
  커밋 메시지 "Add OSM data for Busan map (via Overpass)" 로 결과가 올라와.
- 버스 정류장 순서·좌표·번호: 부산버스정보시스템 공공데이터 API
  (저장소 Secret BUSAN_BIMS_KEY 등록돼 있음). 노선 추가는 fetch_bus_stops.py 의 LINES 에.
- 버스 선: python3 scripts/route_buses.py (정류장 사이를 OSM 도로 최단경로로 연결,
  일부 구간만 그릴 노선은 SEGMENTS)
- 웹 데이터: python3 scripts/build_webapp.py (노선 순서는 ORDER)
- 확인: cd web && python3 -m http.server 후 Playwright 로 아이폰 크기 스크린샷.

품질 기준: 대충 말고 고퀄로. 바꾼 건 화면으로 직접 확인하고 게시해줘.
```
