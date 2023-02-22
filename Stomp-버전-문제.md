### Stomp 버전 문제 

![image](https://user-images.githubusercontent.com/109337855/220599585-3b1c8d7d-4e1b-4086-8e8b-1e4f6a797fa8.png)

StompJs와 SockJs 를 이용한 1:1채팅기능 구현중, send 메서드가 작동하지 않으며, 위와같은 오류메세지가 출력되었다.
![image](https://user-images.githubusercontent.com/109337855/220599480-eabb501f-42fb-482c-8e4b-1125ab509b9a.png)

다시 공식문서를 읽고 코드를 확인해보니 import하여 클라이언트를 생성하고 있는 stomp는 제일 최신 버전이였고, 사용하려 했던 send 메서드는 이전 버전의 메서드였다 

-> stomp의 버전을 하나 낮추어 해결 