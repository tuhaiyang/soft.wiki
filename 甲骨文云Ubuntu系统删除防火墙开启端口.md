Ubuntu 镜像默认设置了 Iptable 规则，会导致端口无法访问，关闭的命令如下  

apt-get purge netfilter-persistent  

reboot  

或者强制删除  

rm -rf /etc/iptables && reboot  

 

安装netstat，以查看端口情况  

sudo apt-get install net-tools  

 

使用netstat查看端口情况  

sudo netstat -tuln  

*这里的-t表示只显示TCP端口，-u用于显示UDP端口（可选），-l表示仅列出监听状态的端口，而-n则使用数字形式显示IP和端口号，而不是尝试解析为主机名和服务名。  

查看特定端口：  

sudo netstat -tuln | grep <port>  