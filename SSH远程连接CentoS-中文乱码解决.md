[root@bogon /]# locale

LANG=zh_CN.UTF-8  
LC_CTYPE="zh_CN.UTF-8"  
LC_NUMERIC="zh_CN.UTF-8"  
LC_TIME="zh_CN.UTF-8"  
LC_COLLATE="zh_CN.UTF-8"  
LC_MONETARY="zh_CN.UTF-8"  
LC_MESSAGES="zh_CN.UTF-8"  
LC_PAPER="zh_CN.UTF-8"  
LC_NAME="zh_CN.UTF-8"  
LC_ADDRESS="zh_CN.UTF-8"  
LC_TELEPHONE="zh_CN.UTF-8"  
LC_MEASUREMENT="zh_CN.UTF-8"  
LC_IDENTIFICATION="zh_CN.UTF-8"  
LC_ALL=  

### 可以看到linux系统中文编码格式为UTF-8,而windows 默认编码格式为GBK.

解决办法： 修改locale.conf  
[root@bogon /]# vi /etc/locale.conf  
然后把里边内容改为：  

LANG="zh_CN.GB18030"  
LANGUAGE="zh_CN.GB18030:zh_CN.GB2312:zh_CN"  
SUPPORTED="zh_CN.UTF-8:zh_CN:zh:en_US.UTF-8:en_US:en"  
SYSFONT="lat0-sun16"  

保存文件。  


最后重启登录：  

[root@bogon ~]# exit  
