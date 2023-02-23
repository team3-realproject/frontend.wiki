유저의 피드백을 받던중 safari Browser에선 d-day가 NaN으로 나오는 에러 발견 
-> javascript내장 date메서드는 safari에서 정상인식 안되는것을 확인

해결 -> javascript의 date 메서드가 아닌 momentjs 라이브러리를 설치하여 로직 재구성 