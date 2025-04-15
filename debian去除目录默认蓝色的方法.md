生成DIR_COLORS文件：  
`dircolors -p >DIR_COLORS  `  
复制文件到系统用户根目录下：  
` cp DIR_COLORS ~/.dir_colors`  


1、这个背景颜色是目录在其他用户可写的情况下默认添加的，可以修改，35就是把目录修改成粉色了，01应该就是设置成粗体：  

`echo "OTHER_WRITABLE 01;35" >> $HOME/.dir_colors`  
2、然后在.bashrc里添加（这个.baskrc可以通过“find / -name .bashrc”命令查找，我的是修改的/home/work/.bashrc）：    

`eval `dircolors $HOME/.dir_colors``  
3、最后执行以下命令，使修改生效：  

`source ~/.bashrc`  