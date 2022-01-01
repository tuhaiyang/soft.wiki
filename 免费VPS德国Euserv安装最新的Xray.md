## 简介：  
Xray目前已经独立运作，截止到这个文章最新版本是1.1.4版本，根据网上的一些测试数据对比  
上网性能比vless罗本还要快上1倍，远超Trojan所以推荐大家安装Xray，接触过Euserv的朋友都了解对于纯IPV6的  
德国小鸡折腾起来会遇到各种问题，所以这篇文章尽量给大家详细的安装步骤！  

给Euserv重新安装一下系统，本篇文章也是以Debian10为例安装  

![](https://i.loli.net/2020/12/23/CQfETtUek15LrDu.png)  

## 一、VPS设置IPV4访问  
因为德国小鸡是纯IPV6地址的，为了能访问Github下载文件所以要设置VPS能访问IPV4地址  

`  echo -e "nameserver 2001:67c:2b0::4•\nnameserver 2001:67c:2b0::6" > /etc/resolv.conf `  
## 二、基本插件安装  
### 1、安装基本插件和curl  
`apt-get update -y && apt-get install curl -y`  
如果报错就把源更换掉 vi /etc/apt/sources.list  
`deb http://mirrors.ustc.edu.cn/debian buster main contrib non-free`  
`deb http://mirrors.ustc.edu.cn/debian buster-updates main contrib non-free`  
`deb http://mirrors.ustc.edu.cn/debian buster-backports main contrib non-free`  
`deb http://mirrors.ustc.edu.cn/debian-security/ buster/updates main contrib non-free`  
## 三、证书安装  
Euserv最难的就是获取证书，大部分脚本也是在这里错误，我们先运行下面的命令，自动安装时候证书错误  
再运行一次这个命令，重新安装自动安装xray命令就可以了  
### 安装 acme.sh   
`curl  https://get.acme.sh | sh -s email=my@example.com`  
### 运行生成证书命令  
`bash /root/.acme.sh/acme.sh --issue -d 域名 --debug --standalone --keylength ec-256 --listen-v6`  
把生成的域名证书文件复制到root根目录下，cp /root/.acme.sh/您的域名_ecc/您的域名.cer /root/xray.pem   
cp /root/.acme.sh/您的域名_ecc/您的域名.key /root/xray.key  
如果还有错误尝试一下下面的命令:   
`yum install socat #通过80端口生成证书的依赖 #centos7系统`     
 `yum install netcat #centos7系统`    
 ​
 `apt-get install openssl cron socat curl   #debian系统 `   
 ` apt-get -y install netcat   #debian系统 `   
 ​
 安装成功后执行 source ~/.bashrc 以确保脚本所设置的命令别名生效` 
## 四、一键安装代码  
`bash <(curl -sL https://s.hijk.art/xray.sh)`  
Cloudflare的CDN，目前只能使用websocket协议，XTLS不支持websocket协议  
![](https://i.loli.net/2020/12/23/ie9W1p2PCtVB3Xg.png)  
剩下的选项就可以默认回车  

需要强调的是Euserv不支持BBR加速，所以在选择BBR的时候要不安装  
![](https://i.loli.net/2020/12/23/ELSF2ygijuIBP3X.png)  
## 五、Qv2ray客户端使用  
![](https://i.loli.net/2020/12/23/blZN8m2DWQzLRXq.png)  
![](https://i.loli.net/2020/12/23/n7ysadxt91GXZI8.png)  
完成.



