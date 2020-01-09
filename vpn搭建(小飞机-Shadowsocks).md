Windows系统搭建vpn参见：    
https://github.com/microexs/PowerAdmin/blob/master/OperationAndMaintenance.md#%E6%90%AD%E5%BB%BAshadowsocks-server    
 
以下讲的是ubuntu系统搭建vpn    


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
