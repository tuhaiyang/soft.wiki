电脑安装完windows10与ubuntu18.04双系统后，Ubuntu的时间总会和Windows的时间相差8小时，原因在于windows认为BIOS时间是本地时间，Ubuntu认为BIOS时间是UTC时间，这样从Ubuntu重启到windows会发现时间相差8小时，Ubuntu会经常与NTP服务器时间进行同步，但Windows不会，所以我们需要将Ubuntu的时间改成本地时间。  

Ubuntu 18.04的系统时间由timedatectl来管理，更改方法是执行这条语句然后重启：  


1.  timedatectl set-local-rtc 1 --adjust-system-clock  

2. 查询硬件时间命令 sudo hwclock  
这样问题就解决了！
