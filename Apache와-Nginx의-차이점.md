Apache : Client에서 요청을 받으면 MPM (Multi Processing Module : 다중처리모듈) 방식으로 처리
대표적으로는 Prefork와 Worker방식이 있다.

- Prefork 방식
 실행중인 프로세스를 복제되어 처리가 된다.   
 각 프로세스는 한번에 한 연결만 처리하고 요청량이 많아질수록   
 프로세스는 증가하지만 복제시 메모리영역까지 복제되어 동작하므로    
 프로세스간 메모리 공유가 없어 안정적

- Worker 방식
 Prefork 동작방식이 1개의 프로세스가 1개의 스레드로 처리가 되었다면   
 Worker 동작방식은 1개의 프로세스가 각각 여러 쓰레드를 사용   
 레드간의 메모리를 공유하며 PreFork방식보다 메모리를 덜 사용   


Nginx : Event Driven 방식으로 프로세스를 fork하거나 쓰레드를 사용하는 아파치와는 달리   
 CPU와 관계없이 모든 IO들을 전부 Event Listener로 미루기 때문에 흐름이 끊기지 않고   
 응답이 빠르게 진행이 되어 1개의 프로세스로 더 빠른 작업이 가능하다.   
 메모리적인 측면에서 Nginx가 System Resource를 적게 처리한다.   


저희 조는 웹 서버를 nginx로 구동하기로 정했습니다.   