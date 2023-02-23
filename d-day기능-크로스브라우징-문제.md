❗️d-day 캐러샐에서 NaN-일 남았습니다 라고 출력이 됩니다 

유저의 피드백을 받던중 d-day가 NaN으로 나오는 에러 발견 
<br>
피드백을 준 유저의 브라우저를 보니 safari를 사용중인것으로 확인<br> 
구글링을 해보니 javascript내장 date메서드를 사용해 생성한 date객체가 safari에서 정상인식 안되는것을 확인
<br>
<br>
❗️해결 -> javascript의 date 메서드가 아닌 momentjs 라이브러리를 설치하여 로직 재구성 