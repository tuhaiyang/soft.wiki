1以管理员权限打开「命令提示符」  

2执行 net stop w32time 命令停用 Windows 时间服务  

3执行 w32tm /unregister 命令注销 Windows 时间服务并从自动从注册表中删除所有设置信息  

4执行 w32tm /register 命令重新注册 Windows 时间服务并将默认设置加载到注册  

5执行 net start w32time 命令重新启动 Windows 时间服务  

6执行 w32tm /resync /nowait 命令强制同步  