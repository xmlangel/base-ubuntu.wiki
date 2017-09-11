cat 명령어와 awk 명령어를 조합해서 가져오면된다.

가져오려는값 (device name, reds completed successfully , write completed successfully)
```
root@agent:/etc/zabbix# cat /proc/diskstats |awk '{print  $3, $4, $8}'
loop0 0 0
loop1 0 0
loop2 0 0
loop3 0 0
loop4 0 0
loop5 0 0
loop6 0 0
loop7 0 0
nbd0 0 0
nbd1 0 0
nbd2 0 0
nbd3 0 0
nbd4 0 0
nbd5 0 0
nbd6 0 0
nbd7 0 0
nbd8 0 0
nbd9 0 0
nbd10 0 0
nbd11 0 0
nbd12 0 0
nbd13 0 0
nbd14 0 0
nbd15 0 0
sda 2783826 759038
sda1 2783818 724457
```
각 필드의 값들은 아래와 같다.

```
What:		/proc/diskstats
Date:		February 2008
Contact:	Jerome Marchand <jmarchan@redhat.com>
Description:
		The /proc/diskstats file displays the I/O statistics
		of block devices. Each line contains the following 14
		fields:
		 1 - major number
		 2 - minor mumber
		 3 - device name
		 4 - reads completed successfully
		 5 - reads merged
		 6 - sectors read
		 7 - time spent reading (ms)
		 8 - writes completed
		 9 - writes merged
		10 - sectors written
		11 - time spent writing (ms)
		12 - I/Os currently in progress
		13 - time spent doing I/Os (ms)
		14 - weighted time spent doing I/Os (ms)
		For more details refer to Documentation/iostats.txt
```

https://www.linux.co.kr/home2/board/subbs/board.php?bo_table=lecture&wr_id=1845
https://docs.oracle.com/cd/E24846_01/html/E23088/spmonitor-4.html
http://elenoa.tistory.com/52