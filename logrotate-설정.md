우분투 리눅스의 경우 기본설치된 경우가 많다. 없다면 apt-get 으로 설치한다.

    apt-get install logrotate

2.1. logroate 설정 파일
/etc/logrotate.d/ 파일명을 지정해서 설정가능하다.

````
/etc/logrotate.d/test
````

````
/var/log/test.log {
    daily
    compress
    rotate 90
    missingok
    notifempty
    size +4096k
    create 644 root root
    sharedscripts
    postrotate
    /etc/init.d/syslog reload
    endscript
}
````
- rotate 옵션으로 몇 개의 백업 파일을 유지 할지 설정 할 수 있다.
- 로테이트주기로 daily, weekly, monthly, yearly를 선택할 수 있다.
- postrotate로 로테이트를 수행 한 후 실행할 스크립트를 설정 할 수 있다. 로테이트를 실행하면 원본파일을 백업 파일로 복사한 후에 삭제한다. 이렇게 되면, 로그를 만드는 애플리케이션은 파일포인터를 잃어버려서 로그를 쌓을 수 없게 된다. 많은 애플리케이션들이 특정 시그널을 받으면 로그파일을 새로 만들도록 해서 이 문제를 해결 하고 있다. 예를 들어 nginx는 USR1 시그널을 받으면 로그파일을 새로 만든다.
- compress : 백업파일을 gzip 압축한다. 압축하고 싶지 않다면 nocompress를 설정하면 된다.
- copytruncate : 대부분의 잘 만든 애플리케이션들은 로그파일을 새로 만들기 위한 시그널 처리 코드를 가지고 있다. 하지만 그렇지 않은 애플리케이션들도 있다. copytruncate를 이용하면 원본파일을 지우지 않고 truncate(파일 크기를 0으로 만든다)한다. 애플리케이션은 파일을 잃어버리지 않으므로 계속 해서 로그를 쓸 수 있다. 다만 파일을 복사하고 truncate 하는 순간 로그를 잃어버릴 수도 있다.
- size : size 보다 로그파일이 클 경우 로테이션을 수행한다. M(메가), K(키로)단위로 설정 할 수 있다.

설정을 한후 강제로 실행하는 방법은  - f 옵션을 이용해서 강제로 logrotate를 실행가능
````
logrotate -f 설정파일명
````

백업 파일의 이름에 날짜가 들어가도록 하려면 설정파일에 dateext만 추가하면 된다.
````
/var/log/test.log {
    daily
    compress
    dateext
    rotate 5
    missingok
    notifempty
    create 644 root root
    copytruncate
}
````
만약 아래와 같은 오류가 생기면.
error: skipping "----" because parent directory has insecure permissions (It's world writable or writable by group which is not "root") Set "su" directive in config file to tell logrotate which user/group should be used for rotation.
생성되는 user 의 권한이 없을 경우 발생하는 케이스로 

su  user user 를 기입해준다.
````
/var/log/test.log {
   su root root
    daily
    compress
    dateext
    rotate 5
    missingok
    notifempty
    create 644 root root
    copytruncate
}
````

참고
- https://brunch.co.kr/@alden/27

- https://www.joinc.co.kr/w/man/12/logrotate