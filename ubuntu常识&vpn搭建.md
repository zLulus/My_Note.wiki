Windows系统搭建vpn参见：    
https://github.com/microexs/PowerAdmin/blob/master/OperationAndMaintenance.md#%E6%90%AD%E5%BB%BAshadowsocks-server    
 
以下讲的是ubuntu系统搭建vpn    
## 使用xshell连接
新建  输入公网IP       
连接，输入账号密码          
or        
ssh 账号@52.224.176.40   弹窗再输入密码         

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

## 安装桌面(待测试)
apt-get install xubuntu-desktop      
atp-get update        
apt-get install xubuntu-desktop         

## vpn 
#### 服务器
root 登陆
```
wget --no-check-certificate https://raw.githubusercontent.com/huanghuixin1/ssr_install/master/install.sh && chmod +x install.sh && ./install.sh
```
```
python /usr/local/ssr_hhx/shadowsocksr/shadowsocks/server.py -p 端口号 -k 密码 -m none -O auth_chain_a -o tls1.2_ticket_auth_compatible &
```
参数说明：
```
-m 加密方式
-O 协议(大写)
-o 混淆(小写)
```
协议参考文档：   
https://github.com/shadowsocksr-backup/shadowsocks-rss/blob/master/ssr.md    
#### Tips
azure服务器，需要开启8899端口的访问   
![1](https://user-images.githubusercontent.com/19277908/36073287-f4f90fe6-0f68-11e8-9ca9-7e93048debd2.png)       
#### 客户端
新建服务器，填写IP地址、密码、端口号即可        
![2](https://user-images.githubusercontent.com/19277908/36073292-145eba7a-0f69-11e8-9ab6-804fb4b0a617.png)    
#### 参考资料
http://www.52hhx.com/index/articleDetail/74      
