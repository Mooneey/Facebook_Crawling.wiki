### 1. Web-Server

+ 개념 
~~~
하드웨어 : Web-Server가 설치되어 있는 컴퓨터  
소프트웨어 : 웹 브라우저 클라이언트로부터 HTTP 요청을 받고, 정적인 컨텐츠(html, css 등)를 제공하는 컴퓨터 프로그램
~~~
+ Web Server의 기능
~~~
HTTP
통신 기록
인증
정적 콘텐츠 관리
HTTPS 지원
콘텐츠 압축
가상 호스팅
대용량 파일 지원
대역폭 스로틀링
~~~
+ Web-Server의 예
~~~
Apache Server, Nginx, IIS(Windows 전용 Web 서버) 등
~~~
### 2. WAS(Web Application Server)
+ 개념
~~~
DB 조회나 다양한 로직 처리를 요구하는 동적인 컨텐츠를 제공하기 위해 만들어진 Application Server
HTTP를 통해 컴퓨터나 장치에 애플리케이션을 수행해주는 미들웨어(소프트웨어 엔진)이다.
“웹 컨테이너(Web Container)” 혹은 “서블릿 컨테이너(Servlet Container)”라고도 불린다.
Container란 JSP, Servlet을 실행시킬 수 있는 소프트웨어를 말한다.
즉, WAS는 JSP, Servlet 구동 환경을 제공한다.
~~~

+ WAS의 기능
~~~
WAS = Web Server + Web Container
Web Server 기능들을 구조적으로 분리하여 처리하고자하는 목적으로 제시되었으며 
분산 트랜잭션, 보안, 메시징, 쓰레드 처리 등의 기능을 처리하는 분산 환경에서 사용함
프로그램 실행 환경과 DB 접속 기능 제공 및 여러 개의 트랜잭션(논리적인 작업 단위) 관리 기능
업무를 처리하는 비즈니스 로직 수행
~~~
+ WAS의 예
~~~
Tomcat, JBoss, Jeus, Web Sphere 등
~~~
### 3. WEB과 WAS의 차이점
![](https://user-images.githubusercontent.com/87687485/129512429-cfaeba15-a1f2-49e5-89a6-90ea9cd4d46b.png)
~~~
#동적 컨텐츠 처리를 수행 가능한가?
WAS는 정적,동적 처리 둘다 가능하지만 정적처리를 WAS가 하게되면 부하가 많이 걸려서 좋지 않음
#한정된 자원 안에서 효율을 내야할 때
사용자의 요청에 맞게 적절한 동적 컨텐츠를 만들어서 제공해야 한다.
이때, Web Server만을 이용한다면 사용자가 원하는 요청에 대한 결과값을 모두 미리 만들어 놓고 서비스를 해야 한다.
하지만 이렇게 수행하기에는 자원이 절대적으로 부족하다.
따라서 WAS를 통해 요청에 맞는 데이터를 DB에서 가져와서 비즈니스 로직에 맞게 그때 그때 결과를 만들어서 제공함으로써 자원을 효율적으로 사용할 수 있다.
#보안강화를 위해 상호보완하여 같이 사용할 수 있음
SSL에 대한 암복호화 처리에 Web Server를 사용
#SSL에 대한 암복호화 처리에 Web Server를 사용

~~~

