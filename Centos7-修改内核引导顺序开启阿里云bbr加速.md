# CentOS7 开启BBR
                                                                                                                                                                                           # 查看CentOS版本                                                                                                                                                                                                                                                                                                                                                                  cat /etc/redhat-release

# 查看内核版本

cat /proc/version

# 在 CentOS 7 上安装新内核
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org  
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm  
yum --enablerepo=elrepo-kernel install kernel-ml
# 查看内核列表
awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg

grub2-set-default "CentOS Linux (4.10.2-1.el7.elrepo.x86_64) 7 (Core)"  或者grub2-set-default 0  
设置默认内核为 最新，比如上面的4.10.2-1.el7.elrepo.x86_64 ，

# 验证

grub2-editenv list

并重启

reboot

# 重启后，编辑 /etc/sysctl.conf，加入或修改下面两行

net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
# 保存后运行 sysctl -p

# 运行 lsmod | grep tcp_bbr 看 BBR 是否已经正常启动，若显示 tcp_bbr 表示已经启动 

# 注：CentOS 7 使用 grub2 作为引导程序。

# 1、查看系统内部内核数：

cat /boot/grub2/grub.cfg |grep menuentry

# 2、配置从默认内核启动：

grub2-set-default "CentOS Linux (3.10.0-693.el7.x86_64) 7 (Core)"

#  3、验证

grub2-editenv list