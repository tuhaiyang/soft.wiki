我本地安装使用的是Ubuntu 英文环境，通过SSH连接Ubuntu服务器后无法正确显示中文

这是因为SSH连接建立过程中会把本地的语言环境发送给远程，  
再将返回得到的字符根据本地的语言环境进行编码解析，  
所以这里我需要对本地的语言环境指定为中文再连接SSH  
先看一下本地的语言设置：echo $LANG ， 或者$ locale

结果显示为en-US.UTF-8

### 一、打开终端，  
输入sudo gedit /etc/default/locale (或者直接打开该目录下对应的文件)。

### 二、将第一默认的字符编码改为utf-8：  
LANG=zh_CN.UTF-8  
LANGUAGE=”zh_CN:zh:en_US:en”   
