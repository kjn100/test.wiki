Laravel 기본환경 구성관련
============

\#1. VirtualBox 설치
----
<a href="https://www.virtualbox.org/wiki/Downloads" target="_blank">*https://www.virtualbox.org/wiki/Downloads*</a>

\#2. Git 설치
----
Git For Windows (<a href="https://git-for-windows.github.io/" target="_blank">*https://git-for-windows.github.io/*</a>)

\#3. Vagrant 설치
----
<a href="https://www.vagrantup.com/downloads.html" target="_blank">*https://www.vagrantup.com/downloads.html*</a>

\#4. Homestead
----
### vagrant laravel box 생성
```command|
vagrant box add laravel/homestead
```
_안되면_
```command|
vagrant box add laravel/homestead https://atlas.hashicorp.com/laravel/boxes/homestead
```

**php 5.6버전 설치시 ** 
```command|
vagrant box remove laravel/homestead
vagrant box add laravel/homestead https://atlas.hashicorp.com/laravel/boxes/homestead/versions/0.3.3/providers/virtualbox.box
```


### Git Bash 실행
> 참고로 Git 저장소를 복제하여 수동으로 홈스테드를 설치할 수 있습니다. 여러분의 "home" 디렉토리안에 Homestead 폴더로 저장소를 복제하면 홈스테드 box가 라라벨(그리고 PHP) 프로젝트의 모든 호스트 역할을 할 것입니다. (설치장소 => C:\Users\사용자홈디렉토리)

### Homestead clone from github
```command|
git clone https://github.com/laravel/homestead.git Homestead
cd Homestead
```

**php 5.6버전 설치시 (v0.3.3) **
```command|
git clone --branch v2.2.1 https://github.com/laravel/homestead.git Homestead
cd Homestead
```


### 초기화
```command|
bash init.sh
```
> ~/.homestead/Homestead.yaml 생성된다.
  
### SSH키 생성
```command|
ssh-keygen -t rsa -C "your@이메일"
```
### Homestead.yaml 설정
---
* **공유 폴더 설정하기** 
```yaml
folders:
    - map: ~/Code
      to: /home/vagrant/Code
      type: "nfs"
```

* **Nginx 사이트 설정하기** 
```yaml
sites:
    - map: homestead.app
      to: /home/vagrant/Code/Laravel/public
      hhvm: true
    
    - map: laravel.dev
      to: /home/vagrant/Code/Laravel/public
      hhvm: true
```
> 사이트를 추가한 후에는, `vagrant provision` 명령을 실행하여야 nginx설정이 업데이트 된다.

* **hosts 파일 수정**  
로컬개발환경이므로,   
Windows `C:\Windows\System32\drivers\etc\hosts`  
Linux `/etc/hosts`  
도메인을 추가/수정한다.  


\#5. Vagrant 구동 및 laravel 설치
----
Homestead 디렉토리에서
* **가상머신 가동**
```command|
vagrant up
```
> **vagrant 자주쓰는 명령어**  
vagrant suspend (일시중지)  
vagrant halt (박스종료 및 가상머신 종료)  
vagrant destory --force (가상머신 파괴)  

* **ssh 연결**
```command
vagrant ssh
```

* **nginx & php-frm 재시작**
```command|
sudo service nginx restart
```

* **php-frm 재시작**
```command|
sudo service php7.0-frm restart
```

* **composer를 통한 라라벨 설치**
```command|
composer create-project laravel/laravel {directory} "~5.0.0" --prefer-dist
```
> `{directory}` 프로젝트명  
`"~5.0.0"`은 라라벨 버전으로 생략하면 최신 안정화 버전으로 설치된다.  
composer create-project laravel/laravel Laravel --no-dev --prefer-dist -vvv
--prefer-dist는 대략 압축되서 빠르게 적용할 수 있는 개념.  
-vvv옵션은 진행상황을 보여준다.  

<br><br>
<br>
<br>

