### 1. sudo apt update 하기 
![1](https://user-images.githubusercontent.com/80608601/129666193-82a27931-f251-4eff-bc51-04ef7f23db37.PNG)

### 2. sudo apt install -y nginx로 nginx 설치하기
![2](https://user-images.githubusercontent.com/80608601/129666196-05c8cb51-f47e-4702-8511-cebc30f41df5.png)

### 3. 현재 도커에 올라간 이미지 확인 후 컨테이너에 nginx 구동 
![3](https://user-images.githubusercontent.com/80608601/129666197-0e860478-cd10-4403-be3e-6a7a978609a7.png)
![4](https://user-images.githubusercontent.com/80608601/129666199-a9bf8d20-5888-4041-971d-b9a2e9c9c287.png)   
nginx를 80포트를 사용하여 컨테이너에 올린 후 컨테이너가 구동하는지 확인      

### 5. ifconfig를 입력해 ip 주소 확인 
![5](https://user-images.githubusercontent.com/80608601/129666203-a8d170c5-8150-4dd3-b0de-8bd0c44fc0c7.png)

### 6. 웹 브라우저에 (http://확인한ip주소) 입력 후 nginx가 돌아가는 것을 확인
![6](https://user-images.githubusercontent.com/80608601/129666205-bd6b00cd-4406-4d52-a7e3-c8c7e91cbc1a.png)

### 7. 네트워크 목록 표시
![image](https://user-images.githubusercontent.com/87687917/129682397-327c1d4a-a740-4e44-a877-c6b93f0c01d9.png)

### 8. 컨테이너 시작
![image](https://user-images.githubusercontent.com/87687917/129682570-2383200c-f6d3-43be-9895-7eacaa30ddc2.png)

### 9. 컨테이너 네트워크 확인
![image](https://user-images.githubusercontent.com/87687917/129682973-e9338106-0f62-41de-9607-c558b924e164.png)
![image](https://user-images.githubusercontent.com/87687917/129683060-c29c1c97-045e-4b14-b58a-a3ff9fbc6fcf.png)
컨테이너 webserver가 bridge 네트워크에 연결되어 있음을 확인

### 10. 컨테이너 연결 네트워크 상세 정보 표시
![image](https://user-images.githubusercontent.com/87687917/129683255-b9c227e1-e611-4ed5-b014-0b88fadc6681.png)
bridge 네트워크는 서브넷이 '172.17.0.0/16'이고 게이트웨이가 '172.17.0.1'이며, 네트워크 안에 컨테이너 'webserver(172.17.0.2/)'가 가동 중이라는 것을 확인