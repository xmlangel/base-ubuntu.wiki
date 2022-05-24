mac 에서 find   명령어로 파일 검색하면 아래와 같은 오류가 항상 나와서 필요한것을 보기가 힘들다. 
```
find: /System/Library/Templates/Data/private/var/spool/mqueue: Permission denied
find: /System/Library/Templates/Data/private/var/spool/postfix/saved: Permission denied
find: /System/Library/Templates/Data/private/var/spool/postfix/trace: Permission denied
find: /System/Library/Templates/Data/private/var/spool/postfix/defer: Permission denied
find: /System/Library/Templates/Data/private/var/spool/postfix/flush: Permission denied
```

' Permission denied' 가 대부분이다.. 

관리자 검색으로 하면 될것같긴 하지만 그래도 뭔가 많이 나옴.. 

이럴땐 에러 레메시지를 null로 보내서 에러메시지가 보이지 않게 하면 된다.

```
find / -name 파일명 2>/dev/null
```