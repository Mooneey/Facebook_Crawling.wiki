1. 개요

* private IP 주소와 global IP 주소를 변환하여 private IP 주소가 할당된 컴퓨터에 대해 인터넷 액세스를 가능하게 할 때 사용하는 기술로는 NAT와 NAPT가 있습니다.


2. NAT(Network Address Translation)

![image](https://user-images.githubusercontent.com/87687917/129687890-cc47dba9-012a-4e0b-b94f-ad7c0b6f5f3b.png)

![image](https://user-images.githubusercontent.com/87687917/129688074-7b50ca25-1795-4b85-9a8f-c309117245bd.png)

* private IP 주소가 할당된 client가 인터넷상에 있는 서버에 액세스 할 때 NAT 라우터는 client의 private IP를 NAT가 가지고 있는 global IP로 변환하여 요청을 송신합니다.

* 응답은 NAT 라우터가 송신처의 client의 private IP 주소로 변환하여 송신합니다.


3. NAPT(Network Address Port Translation)

![image](https://user-images.githubusercontent.com/87687917/129688161-35cb601e-b603-4422-a459-35518958fa56.png)

* private IP와 함께 port도 같이 변환하는 기술입니다.

* private IP를 global IP로 변환할 때 private IP별로 서로 다른 port로 변환합니다.

* Linux에서 NAPT를 구축하는 것을 IP 마스커레이드라고 부릅니다.
