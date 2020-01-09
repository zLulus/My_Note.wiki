转载自下面链接
[ssr_install](https://github.com/huanghuixin1/ssr_install)    
[ssr（shadowsocksr）安装教程](https://www.52hhx.com/index/articleDetail/74)      

1.进入你的控制台页面， root 登陆 然后把下面的一坨代码走一个
```
wget --no-check-certificate https://raw.githubusercontent.com/huanghuixin1/ssr_install/master/install.sh && chmod +x install.sh && ./install.sh
```
2.见到这个地方表示安装完成， 会占用本地的 8899端口


这里略改一下命令     
Encryption改为aes-256-cfb    
密码修改bb123456    
端口号为8899    
```
python /usr/local/ssr_hhx/shadowsocksr/shadowsocks/server.py -p 8899 -k bb123456 -m aes-256-cfb -O auth_chain_a -o tls1.2_ticket_auth_compatible &
```

#### 参考资料
[Conoha搭建Shadowsocks教程](https://www.cnblogs.com/cobcmw/p/9937422.html)