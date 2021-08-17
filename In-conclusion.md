### Web-server
 - Web-server를 Docker를 이용해 구현하며 Nginx를 이용합니다.     
이유는 저희가 가진 한정된 컴퓨터 자원으로는 System Resource를 적게 차지하는 Nginx가 적합하다는 결론이 났습니다.    
 - HTTP Method의 GET과 POST중 GET을 이용하기로 하였는데 간단한 입력값 출력만 받아도 된다 생각해   
POST 대신 GET을 이용하기로 했습니다.




### Was-server
 - Was-server는 Vms으로 구동 후 python3.8를 설치했습니다.