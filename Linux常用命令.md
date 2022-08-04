## 使用xshell/cmd连接
新建  输入公网IP       
连接，输入账号密码          
or        
ssh 账号@IP   弹窗再输入密码         

## root登录
#### 开启root(不做也可以)
First, You need to enable the root account:   
这一步设置UNIX Password，后面三个命令不需要执行    
```
#sudo passwd root
```
Then you need to enable the root login for ssh editing the file /etc/ssh/sshd_config (the default value in Azure VMs is PermitRootLogin without-password, so you need to change/comment it):
```
#PermitRootLogin without-password
PermitRootLogin yes
```
Finally, you need to reload/restart the ssh service:
```
#sudo service ssh reload
```
#### 设置root密码
用当前登录用户打开终端，在终端输入命令         
```
sudo passwd
```
输入当前用户的密码然后回车        
会提示输入新密码，输入完成后回车       
然后提示再输入一次新密码以确认，然后回车，设置成功       
注意：这个新密码就是root的密码，可以与当前用户的密码不同        
在终端中输入     
```
su root
```
然后输入root的密码，验证成功即可切换到root用户       

## 文件管理
xftp   
在xshell中可以直接拖拽文件上传    
#### 目录
返回上一目录
```
cd ..
```
进入下一目录
```
cd folerName
```
创建文件夹
```
mkdir FolderName
```
[cd目录相关资料](http://c.biancheng.net/view/722.html)

#### 文件相关
查询文件
```
ls
```
查询文件
```
find ...
```
创建文件
```
touch fileName
```
[linux创建文件](https://blog.csdn.net/qq_41622739/article/details/95921494)
删除文件
```
rm fileName
```
删除文件夹
```
rm -rf folerName
```
解压zip
```
unzip fileName
```
编辑vim    
```
vim fileName
```
进入命令模式  
按`i`进入输入模式  
编辑完成，按`ESE`回到命令模式  
按`w`保存，按`q`退出    
set paste是进入粘贴模式    
dd是删除当前行    
[Linux vi/vim](https://www.runoob.com/linux/linux-vim.html)    

## http访问
```cmd
curl http://www.yahoo.com
```

## 查询IP
内网IP
```cmd
ifconfig -a
```
外网IP：本质上是访问第三方网站查询IP
```cmd
curl http://httpbin.org/ip
```

## 编辑文件
```
vim xxx（文件路径）
```
按`i`进入编辑模式
编辑完成后，按`ESE`退出编辑模式
保存
```
:wq
```
不保存退出
```
:q!
```
#### 参考资料
[Linux 使用vim命令编辑文件内容](https://www.cnblogs.com/chy18883701161/p/12341451.html)