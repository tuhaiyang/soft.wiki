## 问：如何区分零售还是批量版呢？  
激活之前要先确定版本是零售还是批量版，Office产品和Windows产品都有零售(Retail)、批量(Volume)之分，零售版需要使用零售(Retail)密钥，而批量版可使用多激活密钥(MAK)或密钥管理服务(KMS)。  

### Windows：一般而言，家庭版、旗舰版为零售版，企业版为批量版，专业版同时支持零售和MAK激活。具体识别方法为，运行或命令提示符输入 slmgr.vbs -dli 回车，然后会有一个弹窗,零售为Retail/OEM，批量为MAK。  

### Office：打开或新建任意office文档，点击左上角文件，再点击账户(office2010为帮助)，零售版有更新的选项，大客户(批量)版有更改产品密钥的选项，零售用过KMS(即网上的180天激活工具)可能二者都有。  

## 1.Kms激活Windows  
Kms也是一种正规的激活方式，激活简单方便，除了激活有效期只有180天外，与永久激活并无不同。推荐经常折腾电脑、重装系统的人使用KMS激活，若你能180天不重装系统，那么激活到期后再次KMS激活即可。  

只有批量(Volume)版本支持KMS激活。如果安装批量版本后从未更改过密钥，可以直接进行kms激活原理的第二步。  

## 问：为什么很多人对KMS嗤之以鼻？  
答：其实这并不是KMS的问题，而是以KMS为激活原理的激活工具的惹的祸。网上的KMS激活工具出于商业原因，这类工具往往带有病毒、劫持主页等流氓行为。所以建议大家不要用激活工具， 
 而是直接用它们的激活原理，只要输入3条命令即可，十分简单。  

## 问：KMS激活原理？  
答：kms激活原理很简单，①安装KMS密钥 ②设定KMS服务器 ③执行激活命令(联网激活)。  

## 问：kms手动激活具体步骤？  
在开始菜单上点击右键，然后选择命令提示符【管理员】点击打开。依次复制下面的命令，然后直接粘贴到命令提示符界面中，回车即可。  

`slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX  

slmgr /skms kms.xspace.in  

slmgr /ato  `
激活以后，为了查看激活的状态，这里我们可以按下键盘的"win+r"打开运行，然后这里我们输入命令slmgr.vbs -xpr，点击确定运行命令！  

这时候出现的窗口中，提示永久激活 或者 激活剩余时间，说明已经激活成功，大家可以自己试试操作。  

#是用于卸载当前电脑的密钥  
slmgr.vbs /upk  

#其中XXXX是密钥，一般用上面的密钥即可，更换成自己系统对应版本密钥  
slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX  

#设置kms服务器地址，kms地址失效，可以尝试其他地址。  
slmgr /skms kms.xspace.in  

#是激活命令，连接到kms服务器进行windows激活  
slmgr /ato  
## 1.Kms激活Office  
各个版本Office安装路径不同，默认为磁盘C,根据自己情况输入,最简单的就是哪个文件夹有ospp.vbs，就在哪里操作。  
32位软件路径是C:\Program Files (x86)\，64位软件路径是C:\Program Files\  

下面以64位软件举例，管理员身份运行CMD。  

`#Office 2010  
cd "C:\Program Files\Microsoft Office\Office14\"  

#Office 2013  
cd "C:\Program Files\Microsoft Office\Office15\"  

#Office 2016 / 2019  
cd "C:\Program Files\Microsoft Office\Office16\"  
完整步骤如下：  

#查看证书          
cscript ospp.vbs /dstatus  

#联网激活          
cscript ospp.vbs /act  

#安装密钥  用对应版本的激活码替换XXXXX ，不要无脑复制粘贴哦        
cscript ospp.vbs /inpkey:NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP  

#卸载密钥          
cscript ospp.vbs /unpkey:NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP  

#显示安装ID      
cscript ospp.vbs /dinstid  

#输入确认ID    [id]为你自己的确认Id  
cscript ospp.vbs /actcid:[id]  

#设定KMS服务器   
cscript ospp.vbs /sethst:kms.jihuo.ma  

#联网激活  
cscript ospp.vbs /act  `
看到 Product activation successful 就是激活成功了。  

## Windows KMS 激活密钥（GVLK Key)  

### Windows 10  
`Windows 10 Professional  
W269N-WFGWX-YVC9B-4J6C9-T83GX  

Windows 10 Professional N  
MH37W-N47XK-V7XM9-C7227-GCQG9  

Windows 10 Enterprise  
NPPR9-FWDCX-D2C8J-H872K-2YT43  

Windows 10 Enterprise N  
DPH2V-TTNVB-4X9Q3-TJR4H-KHJW4  

Windows 10 Education  
NW6C2-QMPVW-D7KKK-3GKT6-VCFB2  

Windows 10 Education N  
2WH4N-8QGBV-H22JP-CT43Q-MDWWJ  

Windows 10 Enterprise 2015 LTSB  
WNMTR-4C88C-JK8YV-HQ7T2-76DF9  

Windows 10 Enterprise 2015 LTSB N  
2F77B-TNFGY-69QQF-B8YKP-D69TJ  

Windows 10 Enterprise 2016 LTSB  
DCPHK-NFMTC-H88MJ-PFHPY-QJ4BJ  

Windows 10 Enterprise 2016 LTSBN   
QFFDN-GRT3P-VKWWX-X7T3R-8B639  

Windows 10 Enterprise G   
YYVX9-NTFWV-6MDM3-9PT4T-4M68B   

Windows 10 Enterprise GN   
44RPN-FTY23-9VTTB-MP9BX-T84FV  `
### Windows 7  
`Windows 7 Professional  
FJ82H-XT6CR-J8D7P-XQJJ2-GPDD4  

Windows 7 Professional N  
MRPKT-YTG23-K7D7T-X2JMM-QY7MG  
Windows 7 Professional E  
W82YF-2Q76Y-63HXB-FGJG9-GF7QX  

Windows 7 Enterprise  
33PXH-7Y6KF-2VJC9-XBBR8-HVTHH  

Windows 7 Enterprise N  
YDRBP-3D83W-TY26F-D46B2-XCKRJ  

Windows 7 Enterprise E  
C29WB-22CC8-VJ326-GHFJW-H9DH4  `
### Office KMS 激活密钥（GVLK Key）  
`Office LTSC Professional Plus 2021  
FXYTK-NJJ8C-GB6DW-3DYQT-6F7TH  
Office Professional Plus 2019  
NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP  

Office Professional Plus 2016  
XQNVK-8JYDB-WJ9W3-YJ8YR-WFG99  

Office 2013 Professional Plus  
YC7DK-G2NP3-2QQC3-J6H88-GVGXT  

Office Professional Plus 2010  
VYBBJ-TRJPB-QFQRF-QFT4D-H3GVB  `