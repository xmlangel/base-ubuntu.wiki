경로 파일이름을 추출하는 스크립트
<pre>
#!/bin/bash

fullfilename=$1
filename=$(basename "$fullfilename")
fname="${filename%.*}"
ext="${filename##*.}"

echo "Input File: $fullfilename"
echo "Filename without Path: $filename"
echo "Filename without Extension: $fname"
echo "File Extension without Name: $ext"
</pre>
https://tecadmin.net/how-to-extract-filename-extension-in-shell-script/#