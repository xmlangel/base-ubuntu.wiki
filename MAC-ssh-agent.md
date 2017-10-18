https://blog.elao.com/en/tech/ssh-agent-does-not-automatically-load-passphrases-on-the-osx-sierra-keychain/

mac 에서 ssh-agent 추가하는 방법

.bashrc 에 아래내용추가

````
ssh-add -K ~/.ssh/my_private_key &> /dev/null
ssh-add -A &> /dev/null
````