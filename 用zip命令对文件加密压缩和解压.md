# 用zip命令对文件加密压缩和解压  

### 压缩：  

zip -re filename.zip filename 回车，输入2次密码  

zip -rP passwork filename.zip filename  passwork是要输入的密码  
 
### 解压：  

unzip filename.zip 按提示输入密码  

unzip -P passwork filename.zip passwork是要解压的密码，这个不会有提示输入密码的操作  
