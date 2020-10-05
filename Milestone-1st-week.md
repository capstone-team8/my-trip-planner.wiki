메인화면(일정 생성) 구현, 지도 검색 & 표시

## 클라이언트
### UI 구성
메인 일정생성 페이지
### 일정 생성
- 검색창 input 서버에 리퀘스트
- 서버 response 장소검색 결과에 리스트 표시
- 장소 리스트중 + 버튼 누르면 등록된 여행지에 표시
- 일정 생성 버튼 클릭시 서버에 등록된 여행지 목록(좌표) 전달
### 지도
- Google maps Javascript API 연동
- 기본 맵으로 한국 center하여 표시
- input으로 받은 좌표에 지도 marker 표시하는 기능 (marker 추가될때마다 지도 recenter)

## 서버
- Google Maps Node.js client library 연동
- 주소 검색 리퀘스트시 Place search(text) 하여 candidates 리턴
- 일정 생성 리퀘스트시 req에서 받은 좌표 출력(일단)

## 엔드포인트
- 주소검색: /api/location/search (GET)
- 일정생성: /api/plan/make (PUT)