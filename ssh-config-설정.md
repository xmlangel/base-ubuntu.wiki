ssh 접속을 간편하게 할수 있다
```
Host company
    HostName company
    User kwang
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/kwang.id_rsa
```