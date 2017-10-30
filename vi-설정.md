# 주석색깔을 검은화면에서 조금잘보이게하기.
:highlight 를 치면 현재 설정된 color list가 나옵니다.

````
:highlight 
````

홈디렉토리 안에 있는 .vimrc 파일에 다음과 같이 추가하여 사용 
````
highlight Comment term=bold cterm=bold ctermfg=4
````

# 한글이 깨질때

````
set encoding=utf-8  or
set encoding=euc-kr
````
형식으로 vi 에서 해주면 encoding 이 바뀜.

```
" Syntax Highlighting
if has(“syntax”)
    syntax on
endif
```

````
echo  "highlight Comment term=bold cterm=bold ctermfg=4">>~/.vimrc
echo  "set encoding=utf-8">>~/.vimrc
`````