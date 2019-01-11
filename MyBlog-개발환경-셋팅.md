## 0.개발 목적
---
```
작년에 진행하다 말았던 프로젝트를 다시 진행하고 싶었음
그 당시에는 거창한 목적이 있었지만 현재는 개인 블로그 개발목적으로 진행할 예정
```

## 1.Tools
---
name|version
----|-------
docker|docker toolbox
ubuntu|16.04
mysql|latest
nginx|1.10.3
tomcat| 7.xx

## 2.dev environment setting
---
```
작년에 진행했던 프로젝트와 구조는 동일
```
![](https://github.com/seongwoopark/coingg/blob/master/docs/imgs/local_development_env.png)

## 2.개발환경 셋팅
---
1.mysqlserver 생성
```
docker run --name mysqlserver -p 3306:3306 -e MYSQL_ROOT_PASSWORD=devpassword -d mysql:[자신이 받은 MYSQL TAG]
```

2.webserver 생성
```
docker run --name springserver -p 8090:8090 --link mysqlserver:mysqlserver -v [클론받은 레파지토리 경로]:/var/www/coin.gg -ti ubuntu:16.04 /bin/bash

-p 옵션 = [hostport]:[containerport]
-v 옵션 = [hostpc에서 contatiner와 공유할 폴더]:[mount 될 container의 폴더] 

```
webserver 환경 구축을 위해 아래의 명령어로 webserver container로 접속
```
docker exec -ti webserver /bin/bash
```

3. nginx 설치
```
sudo apt-get install nginx
```
4. tomcat 설치
```
1. shared volume을 통해 container로 tomcat7.tar.gz 전송
2. 설치를 원하는 경로 압축해제    tar -zxvf tomcat7.tar.gz
```

5. 환경 구성 중 tip

* contatiner 실행 명령어
```
docker exec -ti [contaner name] /bin/bash
```
* 방화벽 관련 문제 해결위한 iptables 권한 문제
```
docker exec -ti --privileged [contaner name] /bin/bash
```
*share volume 경로 
```
/c/shared 와 같은 경로는 권한문제 때문에 안되는 듯 /c/Users/shared 변경 후 작동확인함
```

위의 기본 설치를 마친 후 아래의 nginx-tomcat 연동을 잘 설명해 놓은 블로그를 통해 환경 설정을 마무리한다.


## 4.reference
---
[nginx-tomcat 연동](http://storyofdream.tistory.com/122)

[seongwoopark](https://github.com/seongwoopark) 

[docker 개념 및 기본명령어](http://pyrasis.com/Docker/Docker-HOWTO)

