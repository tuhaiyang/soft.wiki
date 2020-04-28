今天介绍一下用BestTrace查看搬瓦工的去程和回程，方便大家更好的对自己的VPS的线路怎么走的作出判断。一般我们更为关心的是VPS的回程，去程其实没太大所谓，回程才是关键，毕竟文件都是通过回程传输到我们本地的。
什么是去程？去程就是你本地到VPS的路由。

什么是回程？与之相对，回程自然就是VPS到你本地的路由。

## 一、本地查看去程
首先我们需要下载一下Best Trace这个软件。

Windows：点此下载。

MacOS：点此下载。

Linux：点此下载。

安卓：点此下载。

iOS：点此下载。

下载完成后，这里以Windows为例，给大家展示一下。当然，安装过程就不多说了。

打开后点击 路由跟踪 进入路由追踪界面。
![](https://www.bandwagonhost.net/wp-content/uploads/2017/12/banwagong_2017-12-26_19-11-43.png)


然后输入你要跟踪的IP即可，比如搬瓦工的测试IP地址：

![](https://www.bandwagonhost.net/wp-content/uploads/2017/12/banwagong_2017-12-26_19-14-01-1024x676.png)

是不是一目了然？如果提示浏览器太旧不用谷歌地图，那么建议更新浏览器，或者使用别的地图。点击上面界面中的“谷歌地图中国版”就可以更换其他地图。

众所周知，59.43就是CN2的IP段，所以去程走的是CN2毫无疑问。

## 二、搬瓦工VPS上查看回程
下面讲一下如何查看回程。回程自然需要在VPS上查看。首先我们需要登陆一下搬瓦工的VPS。如何登陆？《搬瓦工VPS登陆SSH教程》。

登陆后，下载Linux版本的BestTrace：

### Ubuntu/Debian：

apt install -y wget zip  
wget https://cdn.ipip.net/17mon/besttrace4linux.zip  

### CentOS：

yum -y install wget zip  
wget https://cdn.ipip.net/17mon/besttrace4linux.zip  

然后解压：  
unzip -d test besttrace*  

授予权限：  
chmod +x besttrace  

然后就可以运行了，比如：

./besttrace 119.6.6.6  
这里的IP是你的本地IP，本地IP如何查看？请前往 www.ipip.net，首页就会显示：
![](https://www.bandwagonhost.net/wp-content/uploads/2017/12/QQ%E6%88%AA%E5%9B%BE20171226192133.png)


在VPS上运行后，会看到下面所示：

root@ubuntu:~# ./besttrace 61.139.2.69  
traceroute to 61.139.2.69 (61.139.2.69), 30 hops max, 60 byte packets  
1    *  
     *  
     *  
2173.254.205.144.static.quadranet.com (173.254.205.144) 0.94 ms AS8100 美国 加利福尼亚州 洛杉矶 quadranet.com 
 
173.254.205.144.static.quadranet.com (173.254.205.144) 0.37 ms AS8100 美国 加利福尼亚州 洛杉矶 quadranet.com 
 
173.254.205.144.static.quadranet.com (173.254.205.144) 0.46 ms AS8100 美国 加利福尼亚州 洛杉矶 quadranet.com  

3 218.30.48.193 7.55 ms AS4134 美国 加利福尼亚州 洛杉矶 CHINATELECOM  
   218.30.48.193 4.72 ms AS4134 美国 加利福尼亚州 洛杉矶 CHINATELECOM  
   218.30.48.193 7.45 ms AS4134 美国 加利福尼亚州 洛杉矶 CHINATELECOM  
4  59.43.182.74 169.99 ms * 中国 广东 广州 电信  
   59.43.182.74 150.83 ms * 中国 广东 广州 电信  
   59.43.182.74 162.29 ms * 中国 广东 广州 电信  
5  59.43.244.130 148.85 ms * 中国 广东 广州 电信  
   59.43.244.130 154.44 ms * 中国 广东 广州 电信  
   59.43.244.130 156.63 ms * 中国 广东 广州 电信  
6   *  
    *  
    *  
7  202.97.94.145 164.33 ms AS4134 中国 广东 广州 电信  
   202.97.94.145 154.00 ms AS4134 中国 广东 广州 电信  
   202.97.94.145 159.37 ms AS4134 中国 广东 广州 电信  
8  202.97.36.226 185.99 ms AS4134 中国 四川 成都 电信  
   202.97.36.226 191.77 ms AS4134 中国 四川 成都 电信  
   202.97.36.226 188.74 ms AS4134 中国 四川 成都 电信  
9 *
   *
   *
10  61.139.113.58 189.48 ms AS4134 中国 四川 成都 电信  
     61.139.113.58 182.74 ms AS4134 中国 四川 成都 电信  
     61.139.113.58 207.75 ms AS4134 中国 四川 成都 电信  
11   ns.sc.cninfo.net (61.139.2.69) 187.58 ms AS4134 中国 四川 成都 电信  
     ns.sc.cninfo.net (61.139.2.69) 182.24 ms AS4134 中国 四川 成都 电信  
     ns.sc.cninfo.net (61.139.2.69) 188.78 ms AS4134 中国 四川 成都 电信  
有几跳，每跳是哪里，最后总的延迟，也是一目了然。可以看到回程也是走的59.43回国，CN2路线，很稳。  

其他  
至此，大家应该都会使用BestTrace来查看去程和回程了。BestTrace目前来看，称作Best并不为过，确实是好用。  