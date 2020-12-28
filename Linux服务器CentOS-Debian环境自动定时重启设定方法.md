第一、安装Crontab

一般我们服务器都默认安装过的，直接执行第二步就可以，但是有些发行版是没有安装的，所以我们不管如何直接先安装一次，如果已经安装或者没安装过的，也无所谓。

1、centos

yum install vixie-cron crontabs
chkconfig crond on
service crond start

2、debian

apt-get install cron
/etc/init.d/cron restart

这里根据我们服务器的环境，然后安装crontab，且启动。

第二、编辑定时自动脚本

crontab -e

在ssh中执行脚本，然后编辑文件。

0 1 * * * /sbin/reboot

丢进去这个脚本，表示每天凌晨1点重启服务器。编辑完毕之后:wq保存退出。

第三、保存退出重启生效  
Debian重启  
/etc/init.d/cron stop  
/etc/init.d/cron start  
CentOS重启  
/etc/rc.d/init.d/crond stop  
/etc/rc.d/init.d/crond start  

这样执行后就可以生效，可以实现我们需要的定时自动重启服务器的功能。其实那朋友说每天需要登录后台重启也是不正确的，我们可以直接登录SSH，然后执行reboot重启，也没有您说的需要登录网站后台点击他的重启按钮。