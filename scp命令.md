### 从服务器下载文件  
scp -i gcp root@192.168.1.100:/root/besttrace4linux.zip /tmp  
scp -P27977 -i bwg haiyang@192.168.1.100:/tmp/speed.log /tmp  
### 上传文件到服务器  
scp -i gcp test.txt root@192.168.1.100:/tmp  
scp -P27977 -i bwg test.txt haiyang@192.168.1.100:/tmp  
