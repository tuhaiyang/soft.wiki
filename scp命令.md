### 从服务器下载文件  
scp -i gcp root@192.168.1.100:/root/besttrace4linux.zip /tmp  
scp -P27977 -i bwg haiyang@192.168.1.100:/tmp/speed.log /tmp  
### 上传文件到服务器  
scp -i gcp test.txt root@192.168.1.100:/tmp  
scp -P27977 -i bwg test.txt haiyang@192.168.1.100:/tmp  

### 复制目录  
### 添加参数 -r即可，大多参数的函数与cp命令中参数含义相同  
scp -r /test haiyang@192.168.1.100:/home/haiyang/test  
