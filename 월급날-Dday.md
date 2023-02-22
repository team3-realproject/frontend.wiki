### 📍 월급날 까지의 d-day를 계산해 메인페이지의 carousel에 출력하자!

사용된 라이브러리 : antd -> 캐러샐구현, momentJs -> d-day 로직구현 

d-day 구현로직 

<img width="515" alt="스크린샷 2023-02-22 오후 9 47 52" src="https://user-images.githubusercontent.com/109337855/220623957-ba1dc4c4-f199-4fb7-a0d2-9a6bc679587e.png">

moment로 생성한 (오늘날짜) 에서 ( 이번년도 - 이번달 - 입력받은월급일)의 차이가 양수라면 다음월급날은 (이번달 +1 - 입력받은 월급일), 차이가 음수라면 (이번년도- 이번달 -입력받은 월급일)로 계산 하여 다음 월급일 배열 생성 

antd 라이브러리의 캐러샐을 사용하여 map을 통해 캐러샐에 출력 -> 다음월급일까지의 일수를 map으로 캐러샐에 출력하고, 일수가 0일경우 d-day!를 출력 

<img width="540" alt="스크린샷 2023-02-22 오후 10 00 09" src="https://user-images.githubusercontent.com/109337855/220626663-03b7b170-ff95-40f8-b088-4a79070b3440.png">





