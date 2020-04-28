### 修改/root目录下的.bashrc文件，将  
 export LS_OPTIONS='--color=auto'  
 eval "`dircolors`"  
 alias ls='ls $LS_OPTIONS'  
 alias ll='ls $LS_OPTIONS -l'  
 alias l='ls $LS_OPTIONS -lA'  
这几行前的注释去掉即可。  
