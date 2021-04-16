## 使用xshell/cmd连接
新建  输入公网IP       
连接，输入账号密码          
or        
ssh 账号@IP   弹窗再输入密码         

## root登录
#### 开启root(不做也可以)
First, You need to enable the root account:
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

## 安装桌面(待测试)
apt-get install xubuntu-desktop      
atp-get update        
apt-get install xubuntu-desktop         

## 参考资料
[UBUNTU的默认root密码是多少，修改root密码](https://jingyan.baidu.com/article/5225f26b0ac250e6fb09084e.html)    