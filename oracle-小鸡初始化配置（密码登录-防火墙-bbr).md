### 系统Ubuntu:
sudo su  
passwd 修改密码  
vim /etc/ssh/sshd_config  
PermitRootLogin yes  #允许root登录  
PasswordAuthentication yes #开启密码登录  
sudo iptables -I INPUT -s 0.0.0.0/0 -p tcp --dport 8888 -j ACCEPT  
sudo iptables -I INPUT -s 0.0.0.0/0 -p tcp --dport 80 -j ACCEPT  
sudo iptables -I INPUT -s 0.0.0.0/0 -p tcp --dport 443 -j ACCEPT  
sudo iptables-save  
sudo apt-get update  
sudo apt-get install iptables-persistent -y  
sudo netfilter-persistent save  
sudo netfilter-persistent reload  

oracle的UB内核可以直接开启bbr  
sudo bash -c 'echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf'  
sudo bash -c 'echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf'  
sysctl -p  

### 查看bbr是否开启成功  
lsmod | grep bbr  