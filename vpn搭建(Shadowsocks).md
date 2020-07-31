## Windows系统搭建vpn
国外服务器下载Shadowsocks Server:    
链接：https://pan.baidu.com/s/1zf-q6KRutbkF7lclGOEGGg    
提取码：ykdb      
编辑config.json这个文件     
```json
{
 "server":"localhost",
 "server_port":1125,//你的端口
 "local_address":"::",
 "local_port":1080,
 "password":"xixihaha^_^",//你的密码
 "timeout":600,
 "method":"chacha20",//加密方式
 "http_proxy": false,
 "auth": false
}
```
编辑好了就保存，之后`运行shadowsocks-server.bat`这个文件     
服务器配置：   
1.云平台配置对应端口：网络安全组-安全规则    
2.设置防火墙：[操作链接](http://www.xitongcheng.com/jiaocheng/win10_article_12908.html)      

#### 其他
Windows系统搭建vpn参见：[链接](https://github.com/microexs/PowerAdmin/blob/master/OperationAndMaintenance.md#%E6%90%AD%E5%BB%BAshadowsocks-server)     
[Install Shadowsocks Server on Windows](https://github.com/shadowsocks/shadowsocks/wiki/Install-Shadowsocks-Server-on-Windows)   

## ubuntu系统搭建vpn 更新
1.连接vps，并重置root密码，以root身份登录([ubuntu常识](https://github.com/zLulus/My_Note/wiki/ubuntu%E5%B8%B8%E8%AF%86))    
```cmd
ssh userName@IP
#输入密码
#重置root密码
#root登录
su root
```
2.安装[shadowsocks](https://github.com/shadowsocks/shadowsocks/tree/master)   
```cmd
apt-get install python-pip
pip install git+https://github.com/shadowsocks/shadowsocks.git@master
```
3.启动    
```cmd
sudo ssserver -p 443 -k password -m aes-256-cfb --user nobody -d start
```

以root登录后，另一种方式[iMeiji/shadowsocks_install](https://github.com/iMeiji/shadowsocks_install/wiki)     
```
wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh
#获得目录权限
sudo chmod -R 777 ./
./shadowsocksR.sh
```
完成后配置密码等内容   
```
Congratulations, ShadowsocksR server install completed!
Your Server IP        :  
Your Server Port      :  
Your Password         :  
Your Protocol         :  
Your obfs             :  
Your Encryption Method:  
```
注意关闭`防火墙`，配置`出入站规则`    

## ubuntu系统搭建vpn    
以下讲的是ubuntu系统搭建vpn    
大部分内容来自      
[ssr_install](https://github.com/huanghuixin1/ssr_install)      
[ssr（shadowsocksr）安装教程](https://www.52hhx.com/index/articleDetail/74)    

## 现成工具 algo
[algo](https://github.com/trailofbits/algo)

## vpn搭建方法1
在虚拟机中执行如下命令(在云平台使用运行脚本的功能即可)
```cmd
#!binsh


# NOTE This is an example that sets up SSH authorization. To use it, you'd need to replace ssh-rsa AA... youremail@example.com with your SSH public.
# You can replace this entire script with anything you'd like, there is no need to keep it

sudo ufw allow 22

# 安装python
apt install python-pip -y
# 没有setuptools会导致ss安装失败
pip install setuptools
# 安装最新版本的ss, 旧版和1.02以后版本的openssl存在兼容性问题
pip install -U https://github.com/shadowsocks/shadowsocks.git
cat~hello.pyEOF
from flask import Flask, redirect
app = Flask(__name__)
@app.route('')
def index()
    redirect(httpscn.bing.comensearch=1&FORM=BEHPTB)
if __name__ == '__main__'
    app.run(host=0.0.0.0, port=80)
EOF
catetcrc.localEOF
# 启动ssserver到80端口
# -k后面填写密码,-p设置端口号
nohup ssserver -p 443 -k password -m aes-256-cfb --user nobody -d start &
# 80端口重定向到百度, 躲gfw封杀
nohup python ~hello.py &
EOF
# 启动ssserver到80端口
# -k后面填写密码,-p设置端口号
nohup ssserver -p 443 -k password -m aes-256-cfb --user nobody -d start &
# 80端口重定向到百度, 躲gfw封杀
nohup python ~hello.py &
``` 

## vpn搭建方法2 
#### 服务器
准备有一台非大陆的vps     
root 登陆    
参考资料:[ubuntu常识](https://github.com/zLulus/My_Note/wiki/ubuntu%E5%B8%B8%E8%AF%86)      
```
wget --no-check-certificate https://raw.githubusercontent.com/huanghuixin1/ssr_install/master/install.sh && chmod +x install.sh && ./install.sh
```
这里修改为自己的.sh文件(.sh内部也修改了链接)     
```
wget --no-check-certificate https://github.com/zLulus/ssr_install/blob/master/install.sh && chmod +x install.sh && ./install.sh
```
见到这个地方表示安装完成， 会占用本地的 8899端口     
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
#### 参数说明
```
-m 加密方式
-O 协议(大写)
-o 混淆(小写)
```
如果你要修改协议和加密方式  请参考如下链接       
[ShadowsocksR 协议插件文档](https://github.com/shadowsocksr-backup/shadowsocks-rss/blob/master/ssr.md)     
#### Tips
azure服务器，需要开启8899端口的访问   
![1](https://user-images.githubusercontent.com/19277908/36073287-f4f90fe6-0f68-11e8-9ca9-7e93048debd2.png)   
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
#### 客户端
新建服务器，填写IP地址、密码、端口号、加密方式即可        
![2](https://user-images.githubusercontent.com/19277908/36073292-145eba7a-0f69-11e8-9ab6-804fb4b0a617.png)    
#### 参考资料
[Conoha搭建Shadowsocks教程](https://www.cnblogs.com/cobcmw/p/9937422.html)        
