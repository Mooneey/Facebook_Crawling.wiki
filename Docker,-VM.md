## Container(Docker)와 VM 비교

### 공통점
 - 리소스 분리 및 할당 이점

### Container(Docker)
 - 운영 체제 가상화
 - 하나의 HostOS 위에 Docker를 설치하고 그 위에 각각의 서비스(Application) 환경들을 설치/운영하는 형태

### VM
 - 하드웨어 가상화
 - 하이퍼바이저 기법을 통해 하나의 HostOS에서 여러 개의 OS를 실행하는 형태

![1](https://user-images.githubusercontent.com/47180810/129511453-57831e5a-36dd-426d-a4fc-48adcccbcc36.png)


***
[ 사용 ] <br>
Dokcer : Web
VM : WAS

## Docker 네트워크 구성(가상 브리지/가상 NIC)
- Docker를 설치하면 서버의 물리 NIC가 docker0라는 가상 브리지 네트워크로 연결됩니다.
- Docker 컨테이너가 실행되면 컨테이너에 172.17.0.0/16이라는 서브넷 마스크를 가진 프라이빗 IP 주소가 eth0으로 자동으로 할당됩니다.
### Docker 네트워크 구성

### 컨테이너의 외부 통신