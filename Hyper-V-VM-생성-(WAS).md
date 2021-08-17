#### 1. 새로만들기 - 가상 컴퓨터 -> 가상 컴퓨터 이름 설정
![1](https://user-images.githubusercontent.com/47180810/129653405-40a02c37-a0d4-4e79-a8ae-c9a2413e96c6.PNG)
<br/><br/>

#### 2. 2세대 클릭
![2](https://user-images.githubusercontent.com/47180810/129653417-85d7c829-e1b7-4887-b512-41f74a6bcc1e.PNG)
<br/><br/>

#### 3. 메모리 4G (4096MB)
![3](https://user-images.githubusercontent.com/47180810/129653429-740eddc6-a16d-45f9-afa5-6d71a403684e.PNG)
<br/><br/>

#### 4. WSL 네트워크로 연결
![4](https://user-images.githubusercontent.com/47180810/129653431-4de33b4a-320b-4650-a0f5-e9725a8800b1.PNG)
- WSL로 연결해서 WSL의 Ubuntu와 통신하기 위함
<br/><br/>

#### 5. 하드 디스크 30GB
![5](https://user-images.githubusercontent.com/47180810/129653437-54ce768d-357b-453c-8bf8-40458e1c84ad.PNG)
<br/><br/>

#### 6. Ubuntu 20.04 이미지 선택
![6](https://user-images.githubusercontent.com/47180810/129653443-c02c16d9-f767-427c-80b9-fe63d4d455ca.PNG)
<br/><br/>

#### 7. 검사점 해제, 보안부팅 해제, 프로세서 2개로 설정
![검사점 해제](https://user-images.githubusercontent.com/47180810/129653515-34276fdf-061a-4ca8-9b67-a7dee25735fd.PNG)
![보안부팅꺼](https://user-images.githubusercontent.com/47180810/129653517-1e95b9c4-e221-4630-95f6-a5aacd851d38.PNG)
![프로세서2](https://user-images.githubusercontent.com/47180810/129653518-39065446-d73e-4be0-8939-0dcf47edf8ed.PNG)
<br/><br/>

#### 8. 언어 설정 : English
![7](https://user-images.githubusercontent.com/47180810/129654012-97ae8267-1b75-4aa3-9746-bec26f1bf156.PNG)
<br/><br/>

#### 9. 키보드 언어 : Korean
![8](https://user-images.githubusercontent.com/47180810/129654018-1864f1e1-cb86-4d92-9db7-9f00ebada5f9.PNG)
<br/><br/>

#### 10. eth0 -> Edit IPv4 선택
![9](https://user-images.githubusercontent.com/47180810/129654025-b73db202-1367-4299-9bb7-b799715087df.PNG)
<br/><br/>

#### 11. 각자 WSL 네트워크에 맞는 IP 입력
![10-1 PNG](https://user-images.githubusercontent.com/47180810/129654247-5bd51e0b-b928-45c3-b82d-939fa7228195.jpg)
- Subnet : CIDR로 입력
- Address : VM에 사용할 IP 입력
- Gateway : WSL 네트워크 IP주소와 동일하게 입력 (Gateway 주소)
- Name servers : KT 도메인 주소 입력 (168.126.63.1, 168.126.63.2)
- Search domains : 공백
<br/>

- WSL 네트워크 IPv4 정보
![WSL-IP](https://user-images.githubusercontent.com/47180810/129654321-2e90cf60-ecaf-4198-aaeb-1e6d96ac4c9a.jpg)
<br/><br/>

#### 12. Proxy는 패스
![11](https://user-images.githubusercontent.com/47180810/129654248-4f8e4cd8-d2a0-47a0-a045-ac925b2fe85c.PNG) 
<br/><br/>

#### 13. Mirror address는 기본 값으로 하고 다음
![12](https://user-images.githubusercontent.com/47180810/129654253-02ec477d-40e5-45af-bdd6-50ef57de2ac7.PNG)
<br/><br/>

#### 14. 디스크 설정도 기본 값으로
![13](https://user-images.githubusercontent.com/47180810/129654257-95c39209-3508-4595-b5d0-7adb720ee91c.PNG)
<br/><br/>

#### 15. 기본 값으로 하고 다음
![14](https://user-images.githubusercontent.com/47180810/129654346-a47d0ab8-ad44-4069-af43-b45036cc4860.PNG)
<br/><br/>

#### 16. 확인 창이 나오면 Continue
![15](https://user-images.githubusercontent.com/47180810/129654350-259a9c8a-185e-455b-b607-ef156dec3ca5.PNG)
<br/><br/>

#### 17. server 이름, 사용자 이름, 패스워드 입력
![16](https://user-images.githubusercontent.com/47180810/129654351-2f7081a8-1814-423b-bac2-2a9b4681f467.PNG)
<br/><br/>

#### 18. SSH 설치 체크하고 다음
![17](https://user-images.githubusercontent.com/47180810/129654355-304e5930-d3c9-44e3-8113-b4fc3f5d9f83.PNG)
<br/><br/>

#### 19. 아무것도 체크하지 않고 다음
![18](https://user-images.githubusercontent.com/47180810/129654357-2670576c-9e57-4791-b1c4-31539b307821.PNG)
<br/><br/>

#### 20. 설치가 진행된 후 Reboot Now 버튼이 생기면 선택해준다. (사진 X)