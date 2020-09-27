ECDSA key fingerprint is SHA256:fgUKMqh7uc3eKsLARARFcMbPEf9msC6VZ2LGm3fAa1k. 
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes 
Warning: Permanently added 'ip' (ECDSA) to the list of known hosts. 
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @ 
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 
Permissions 0644 for '/root/.ssh/id_rsa' are too open. 
It is required that your private key files are NOT accessible by others. 
This private key will be ignored. 
Load key "/root/.ssh/id_rsa": bad permissions 

以获得更安全的系统。否则，将权限更改为不太开放的方式即可。 

要更改权限，请使用 

chmod  400 ~/.ssh/id_rsa 