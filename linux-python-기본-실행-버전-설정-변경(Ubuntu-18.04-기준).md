### 1. 개요
* `우분투 18.04`를 처음 설치하고 python을 실행하면 `python 2.7`이 기본적으로 실행됩니다.
*  이에 `python 2.7`을 다른 버전으로 변경하는 방법에 대해 확인하고자 합니다.

### 2. python2, python3 입력(버전 확인)
* 터미널 실행 후 python 입력(python2, python3)
* 확인 후 `ctrl + d`로 나가기

### 3. python 버전 3.8로 업데이트 및 설치
* `sudo apt install python3.8`

### 4. python 기본 버전을 변경해야 하는 경우의 명령어
* `sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.8 1`

### [결론] 모듈2 프로젝트 WAS서버 : 버전 `Ubuntu 20.04`
* VM에서 우분투를 실행해서 `python 3.8`으로 버전을 구성하지 않아도 될 수 있도록 기본적으로 `python 3.8`이 구축되어 있는 Ubuntu 20.04로 환경을 구축하기로 했습니다.


***

### `python3` -> `python` 명령어로 사용하기
- Ubuntu 20.04를 설치 시 `python3.8`이 기본으로 설치되어 있는 모습을 볼 수 있다.

![image](https://user-images.githubusercontent.com/47180810/129664958-df7140ff-4e54-4c3a-8e8f-7e3fedf45d8d.png)
<br/><br/>

- 이 때 `python --version `명령어는 동작을 안 하기 때문에 `alias python="python3"` 명령어를 통해 별칭을 준다.
> 이 방법은 컴퓨터를 재부팅하면 초기화가 되어 다시 명령어를 입력해야 한다.

![image](https://user-images.githubusercontent.com/47180810/129665082-de72d5d3-bac0-49de-9713-9b9db175d5a4.png)
<br/><br/>

- 영구적으로 `python3` 명령어를 `python`으로 사용하는 방법
> vi ~/.bashrc

![image](https://user-images.githubusercontent.com/47180810/129665508-2bcce72a-7299-4d57-995f-1019fdd4a73d.png)
<br/><br/>

> .bashrc 파일 안에  `alias python="python3"`를 입력하고 저장한다.

![20](https://user-images.githubusercontent.com/47180810/129665837-5b156dcc-c798-4129-a49c-0bd3c0b2aafa.png)
<br/><br/>

> 컴퓨터를 재부팅하고 동작하는지 확인

![image](https://user-images.githubusercontent.com/47180810/129665998-821692b3-b85f-4754-b218-1595acce5235.png)