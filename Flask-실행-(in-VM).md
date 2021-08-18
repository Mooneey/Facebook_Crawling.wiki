#### 1. `python 3.8` 확인
> `python3 --verison`

![image](https://user-images.githubusercontent.com/47180810/129839291-e71e413d-3552-4042-b05a-87a151d1d193.png)
<br/><br/>


#### 2. pip 설치
> `sudo apt install python3-pip`

![image](https://user-images.githubusercontent.com/47180810/129839384-5b64fbc4-39d2-4ea7-83d3-48919c6b9928.png)
<br/>
> pip 설치 확인

![image](https://user-images.githubusercontent.com/47180810/129839582-5c8b2817-dbae-455d-bd72-8ef6447aeae8.png)
<br/><br/>


#### 3. flask 설치
> `pip install flask`

![image](https://user-images.githubusercontent.com/47180810/129839960-51acb46c-b90e-4f9a-bc8d-a8f1b4e844f4.png)
<br/><br/>


#### 4. flask-restx 설치
> `pip install flask-restx`

![image](https://user-images.githubusercontent.com/47180810/129840359-bf7ea85d-d7f6-449a-b4dd-a1bd580af37d.png)
<br/><br/>


#### 5. flaks 설치 확인
> `pip freeze | more`

![image](https://user-images.githubusercontent.com/47180810/129840469-e3078cb4-fc03-4660-91d0-27375715405b.png)
<br/><br/>


#### 6. flaks 실행
> `vi flask01.py` 후 사진과 같이 내용 작성

![image](https://user-images.githubusercontent.com/47180810/129840968-88523f96-efbb-4dce-9bcb-af228a115584.png)
<br/>
> 이 때 포트 번호를 5000번으로 변경 하였다. 포트를 안 바꾸면 Permission Denied 에러가 뜬다.
<br/>

> `python3 flask01.py` 파이썬 파일 실행 (IP주소 = VM의 IP주소와 동일)

![image](https://user-images.githubusercontent.com/47180810/129841128-290c7bf7-29fd-47df-839b-c5c3091feddd.png)
<br/><br/>

> 해당 IP와 포트로 접속하면 Hello World 화면이 뜨는 것을 볼 수 있다.

![image](https://user-images.githubusercontent.com/47180810/129841266-2dff9722-b6d3-4fd5-bd47-f3112ef923dd.png)
