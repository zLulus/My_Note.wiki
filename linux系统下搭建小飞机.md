转载自下面链接    
[ssr_install](https://github.com/huanghuixin1/ssr_install)      
[ssr（shadowsocksr）安装教程](https://www.52hhx.com/index/articleDetail/74)        

一切的前提都是你有一台非大陆的vps     
1.进入你的控制台页面， `root`登陆    
先使用创建虚拟机时设置的用户（非root用户）登录    
使用ssh连接（Windows在命令行中执行）
```
ssh username@linuxIP
eg.
ssh root@xxx.xxx.xxx
```
然后输入密码      
![1](https://user-images.githubusercontent.com/19277908/72039107-b8cd3f80-329b-11ea-91bb-1e4561e71197.png)     
![2](https://user-images.githubusercontent.com/19277908/72039108-b8cd3f80-329b-11ea-9e0a-c2cd599cbb28.png)    
这样就是连接成功         
接下来重置密码    
```
sudo passwd
```
输入新密码     
使用root登录   
```
su root
```
输入刚刚设置的密码     
接下来执行下面的命令         
```
wget --no-check-certificate https://raw.githubusercontent.com/huanghuixin1/ssr_install/master/install.sh && chmod +x install.sh && ./install.sh
```
这里修改为自己的.sh文件(.sh内部也修改了链接)     
```
wget --no-check-certificate https://github.com/zLulus/ssr_install/blob/master/install.sh && chmod +x install.sh && ./install.sh
```
2.见到这个地方表示安装完成， 会占用本地的 8899端口     
![d40f4730bb2311e792a2e1e2966d1ccd](https://user-images.githubusercontent.com/19277908/72038097-34c58880-3298-11ea-8f72-c31c86271d68.jpg)      
启动命令是      
```
python /usr/local/ssr_hhx/shadowsocksr/shadowsocks/server.py -p 8899 -k 52hhx.com -m none -O auth_chain_a -o tls1.2_ticket_auth_compatible &
```
这里略改一下命令     
Encryption改为aes-256-cfb    
密码修改bb123456    
端口号为8899    
```
python /usr/local/ssr_hhx/shadowsocksr/shadowsocks/server.py -p 8899 -k bb123456 -m aes-256-cfb -O auth_chain_a -o tls1.2_ticket_auth_compatible &
```
脚本会把启动命令放到 /etc/rc.local 开启会自动启动     
3. 在需要翻墙的电脑上下载客户端     
配置IP、密码、端口号、Encryption      
![e2d13e30bb2411e792a2e1e2966d1ccd](https://user-images.githubusercontent.com/19277908/72038098-34c58880-3298-11ea-8152-7977505a65a1.jpg)      
4. 如果你要修改协议和加密方式  请参考如下链接       
[ShadowsocksR 协议插件文档](https://github.com/shadowsocksr-backup/shadowsocks-rss/blob/master/ssr.md)     

#### 其他
修复缺少PIP    
Ubuntu      
```
apt-get install python-pip
``` 
centos        
```
wget https://bootstrap.pypa.io/get-pip.py(sudo) \
python ./get-pip.pyrm get-pip.py
```

#### 参考资料
[Conoha搭建Shadowsocks教程](https://www.cnblogs.com/cobcmw/p/9937422.html)        
[UBUNTU的默认root密码是多少，修改root密码](https://jingyan.baidu.com/article/5225f26b0ac250e6fb09084e.html)    