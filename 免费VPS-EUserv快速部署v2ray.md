## 一、前期准备  
1. 域名一个  

2. Cloudflare账号  

3. 域名已经由Cloudflare接管，并添加AAAA记录打开小云朵解析成功，SSL/TLS中选择完全模式  

## 二、修改EUserv的域名  

登陆euserv界面后选择你的vps，在server date选项中更改域名为你申请的域名  

## 三、VPS设置IPV4访问  

注：这篇文章是以Debian9为例子来安装，你可以重新安装一下系统  

1. SSH连接到你的VPS，还不会SSH连接的看上期文章  

2. 输入下面代码修改nameserver  

` echo -e "nameserver 2001:67c:2b0::4•\nnameserver 2001:67c:2b0::6" > /etc/resolv.conf`

3.安装Curl  
` apt-get update -y && apt-get install curl -y`

4.v2ray一键安装代码  
` source <(curl -sL https://multi.netlify.app/v2ray.sh) --zh`

安装完成自动生成的是V2ray+TCP这种模式，如果你支持IPV6地址，你就可以用客户端软件上网了  

## 四、修改v2ray  

因为还有很多没有IPV6地址的朋友，所以我们还要修改v2ray让IPV4可以访问，  

1.SSH连接后我们输入v2ray回车就会显示中文的控制面板  

2.选择3 更改配置，进入到另一个界面    

3.再选11，输入你的域名，  

4.选择1、443端口  

5.选择1、Let Encrypt生成证书  

6.等待证书申请完成  

7.生成完成后会回到管理主界面  

8.选择4、查看配置就会生成vmess链接  

## 五、常用命令

v2ray [-h|--help] [options]  
     -h, --help             &#8195;&#8195;查看帮助  
     -v, --version          &#8195;&#8195;查看版本号  
     start                  &#8195;&#8195;启动 V2Ray  
     stop                   &#8195;&#8195;停止 V2Ray  
     restart                &#8195;&#8195;重启 V2Ray  
     status                 &#8195;&#8195;查看 V2Ray 运行状态  
     new                    &#8195;&#8195;重建新的v2ray json配置文件  
     update                 &#8195;&#8195;更新 V2Ray 到最新Release版本  
     update.sh              &#8195;&#8195;更新 multi-v2ray 到最新版本  
     add                    &#8195;&#8195;新增mkcp + 随机一种 (srtp|wechat-video|utp|dtls|wireguard) header伪装的端口(Group)  
     add [wechat|utp|srtp|dtls|wireguard|socks|mtproto|ss]       &#8195;&#8195;新增一种协议的组，端口随机,如 v2ray add utp 为新增utp协议  
     del                    &#8195;&#8195;删除端口组  
     info                   &#8195;&#8195;查看配置  
     port                   &#8195;&#8195;修改端口  
     tls                    &#8195;&#8195;修改tls  
     tfo                    &#8195;&#8195;修改tcpFastOpen  
     stream                 &#8195;&#8195;修改传输协议  
     cdn                    &#8195;&#8195;走cdn  
     stats                  &#8195;&#8195;v2ray流量统计  
     iptables               &#8195;&#8195;iptables流量统计  
     clean                  &#8195;&#8195;清理日志  
     log                    &#8195;&#8195;查看日志   

## 六、VPS增加SWAP（不需要）  
`wget https://www.moerats.com/usr/shell/swap.sh && bash swap.sh`