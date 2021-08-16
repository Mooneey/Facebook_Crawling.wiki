1. 개요
* 우분투 18.04를 처음 설치하고 python을 실행하면 python 2.7이 기본적으로 실행됩니다.
*  이에 python 2.7을 다른 버전으로 변경하는 방법에 대해 확인하고자 합니다.

2. python2, python3 입력(버전 확인)
* 터미널 실행 후 python 입력(python2, python3)
* 확인 후 ctrl + d로 나가기

3. python 버전 3.8로 업데이트 및 설치
* sudo apt install python3.8

4. python 기본 버전을 변경해야 하는 경우의 명령어
* sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.8 1

**5. 모듈2 프로젝트 WAS서버 : 버전 Ubuntu 20.04**
* VM에서 우분투를 실행해서 python 3.8으로 버전을 구성하지 않아도 될 수 있도록 기본적으로 python 3.8이 구축되어 있는 Ubuntu 20.04로 환경을 구축하기로 했습니다.