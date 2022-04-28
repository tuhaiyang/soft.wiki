# 方法一：  
在第一次的引导界面，按shift+O，输入  
`systemMediaSize=min`  

官方给了min、small、max三种挡位可以选择，注意，输入数字无效。  

min     33GB闪存空间，个人实际测试，在7.0.U2，min大小在25G左右。  
small   69GB闪存空间  
max     占用全部空间  
# 方法二：推荐 

修改引导U盘里的boot.cfg文件，注意，如果是UEFI启动，则修改EFI文件夹下的boot.cfg文件，否则不生效。  

找到kernelopt=runweasel o……这一行，修改为   
 
`kernelopt=runweasel systemMediaSize=min`  


保存，然后什么都不用动，正常安装系统就可以。  
