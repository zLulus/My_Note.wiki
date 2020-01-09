[ssr_install](https://github.com/huanghuixin1/ssr_install)
[ssr（shadowsocksr）安装教程](https://www.52hhx.com/index/articleDetail/74)

这里略改一下命令     
Encryption改为aes-256-cfb    
密码修改bb123456    
端口号为8899    
```
python /usr/local/ssr_hhx/shadowsocksr/shadowsocks/server.py -p 8899 -k bb123456 -m aes-256-cfb -O auth_chain_a -o tls1.2_ticket_auth_compatible &
```