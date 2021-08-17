Apache : Client에서 요청을 받으면 MPM (Multi Processing Module : 다중처리모듈) 방식으로 처리
대표적으로는 Prefork와 Worker방식이 있다.

![1](https://user-images.githubusercontent.com/80608601/129645365-dbc85633-480e-4d84-85b0-89bbab63fc17.png)   

- Prefork 방식
 실행중인 프로세스를 복제되어 처리가 된다.   
 각 프로세스는 한번에 한 연결만 처리하고 요청량이 많아질수록   
 프로세스는 증가하지만 복제시 메모리영역까지 복제되어 동작하므로    
 프로세스간 메모리 공유가 없어 안정적

![2](https://user-images.githubusercontent.com/80608601/129645388-6518458a-98b0-4838-98c0-4ec31f398678.png)   

- Worker 방식
 Prefork 동작방식이 1개의 프로세스가 1개의 스레드로 처리가 되었다면   
 Worker 동작방식은 1개의 프로세스가 각각 여러 쓰레드를 사용   
 레드간의 메모리를 공유하며 PreFork방식보다 메모리를 덜 사용   

![3](https://user-images.githubusercontent.com/80608601/129645398-db617071-292a-409a-951b-f1680e4fe7ab.png)   




Nginx : Event Driven 방식으로 프로세스를 fork하거나 쓰레드를 사용하는 아파치와는 달리   
 CPU와 관계없이 모든 IO들을 전부 Event Listener로 미루기 때문에 흐름이 끊기지 않고   
 응답이 빠르게 진행이 되어 1개의 프로세스로 더 빠른 작업이 가능하다.   
 메모리적인 측면에서 Nginx가 System Resource를 적게 처리한다.   

![4](https://user-images.githubusercontent.com/80608601/129645421-4e787457-a9f9-44d7-9070-672149168505.png)   






![5](https://user-images.githubusercontent.com/80608601/129645441-413e1f42-00c4-42a4-8d26-aa9f18b3a545.png)   

저희 조는 cpu와 메모리 자원이 많지 않다고 생각되어 시스템 리소스가 적게 차지하는 Nginx로 WEB서버를 구동하기로 했습니다.