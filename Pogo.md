uname -a 명령어로 Architecture를 확인할수 있음


````
Pogoplug:~$ uname -a
Linux Pogoplug 2.6.22.18 #81 Tue Oct 19 16:05:00 PDT 2010 armv5tejl unknown
````
````
Pogoplug:~$ cat /proc/cpu
cpu/     cpuinfo
Pogoplug:~$ cat /proc/cpuinfo
Processor	: ARM926EJ-S rev 1 (v5l)
BogoMIPS	: 1192.75
Features	: swp half thumb fastmult edsp
CPU implementer	: 0x56
CPU architecture: 5TE
CPU variant	: 0x2
CPU part	: 0x131
CPU revision	: 1
Cache type	: write-back
Cache clean	: cp15 c7 ops
Cache lockdown	: format C
Cache format	: Harvard
I size		: 16384
I assoc		: 4
I line length	: 32
I sets		: 128
D size		: 16384
D assoc		: 4
D line length	: 32
D sets		: 128

Hardware	: Feroceon-KW
Revision	: 0000
Serial		: 0000000000000000
````
fdisk 로 USB 파티션생성및 포멧

````
cd /tmp
wget http://sg.mirror.archlinuxarm.org/os/pogoplug/mke2fs
chmod +x mke2fs
./mke2fs /dev/sda1
```