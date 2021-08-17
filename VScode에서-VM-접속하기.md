## VScode에서 Hyper-V의 VM으로 원격 접속하는 방법

#### 1. 접속하려는 VM의 IP주소를 확인한다

![image](https://user-images.githubusercontent.com/47180810/129645807-0d5013d9-8796-460b-9713-ea272425cde8.png)
<br/><br/>

#### 2. VScode를 실행하고 확장 메뉴에서 Remote - SSH를 검색한다. 게시자인 Microsoft와 별점을 확인 후에 설치!

![image](https://user-images.githubusercontent.com/47180810/129646027-59a704e7-2a5a-470b-81ca-c1973a4e98bd.png)
<br/><br/>

#### 3. 원격탐색기 메뉴에 들어가서 SSH Targets이 선택된 것을 확인! </t> 톱니바퀴 모양을 클릭 후 C:\Users\user\.ssh\config 클릭

![image](https://user-images.githubusercontent.com/47180810/129648812-b2810447-0a1c-4d0c-b00d-963a74868036.png)
<br/><br/>

#### 4. 다음과 같은 내용 작성 후 저장
![image](https://user-images.githubusercontent.com/47180810/129649689-13d2319c-ec37-474e-899d-9203cb910f35.png)
- Host : 이름
- HostName : VM의 IP주소
- User : VM의 사용자 이름
<br/><br/>

#### 5. Connect to Host in New Window 버튼 클릭
![image](https://user-images.githubusercontent.com/47180810/129649773-52cc4ad1-dde9-480e-a65b-47d519c2df68.png)
<br/><br/>

#### 6. 플랫폼 선택 창이 나오면 Linux를 클릭 후 패스워드 입력 (플랫폼 선택 창은 캡쳐를 못했어요..)
![image](https://user-images.githubusercontent.com/47180810/129649870-77072a58-8d6d-419c-ab40-5cf852c76528.png)
<br/><br/>

#### 7. 접속 완료
![image](https://user-images.githubusercontent.com/47180810/129649922-ca803f26-4c87-4e24-b982-dda8890df356.png)
<br/><br/>

#### (추가) 폴더열기 -> /home/moon/ 위치를 선택하여 작업 폴더를 홈 디렉터리로 설정 (다른 폴더도 지정 가능) 
![image](https://user-images.githubusercontent.com/47180810/129649951-3c879285-0e17-45ff-b1c5-a0785518e497.png)
![image](https://user-images.githubusercontent.com/47180810/129650092-f7629f07-0bbb-4326-848b-d598d8834c65.png)
