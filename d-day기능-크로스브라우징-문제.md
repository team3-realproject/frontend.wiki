❗️d-day 캐러샐에서 NaN-일 남았습니다 라고 출력이 됩니다 

유저의 피드백을 받던중 d-day가 NaN으로 나오는 에러 발견 
<br>
피드백을 준 유저의 브라우저를 보니 safari를 사용중인것으로 확인<br> 
구글링을 해보니 javascript내장 date메서드를 사용해 생성한 date객체가 safari와 IE에선 정상인식 안되는것을 확인<br>

해결방안은 여러가지가 있었다. <br>
yyyy-mm-dd로 생성하고 있는 date들을 yyyy/mm/dd 형태로 바꾸는것 -> replace함수를 사용해 "-"를 "/"로 바꾸기 <br>
혹은  yyyy-mm-ddThh:mm:ss와 같이 시,분,초 포함하기 <br>
그러나 입력받을 필요도 사용할 일도 없는 시, 분, 초와같은 정보를 사용하고 싶지 않았고, date객체를 생성할때 마다 replace를 하기엔 너무 번거롭고 휴먼에러(ㅎ)를 낼것 같았다.<br>
그래서 선택한 방법은 혹시나 생겨날 다른 에러를 원천봉쇄해줄 moment.Js 사용하기!
<br>
<br>
❗️해결 -> javascript의 date 메서드가 아닌 momentjs 라이브러리를 설치하여 로직 재구성 