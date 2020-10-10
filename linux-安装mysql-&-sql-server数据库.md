## mysql
#### 
安装mysql指令
```
sudo apt-get install mysql-server
sudo apt install mysql-client
sudo apt install libmysqlclient-dev
```
查看是否安装成功
```
sudo netstat -tap | grep mysql
```
编辑文件/etc/mysql/mysql.conf.d/mysqld.cnf
```
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
```
设置mysql允许远程访问
修改编码方式
在[mysqld]下添加一行character_set_server=utf8

进入mysql服务，执行授权命令
```
mysql -uroot -p 
提示输入密码
grant all on *.* to root@'%' identified by '你的密码' with grant option;
flush privileges;
```
执行quit命令退出mysql服务
```
quit
```
重启mysql
```
service mysql restart
```

[在Ubuntu16.04下安装mysql](https://blog.csdn.net/xiangwanpeng/article/details/54562362)   
[Ubuntu16.04上安装MySQL（详细过程）](https://blog.csdn.net/weixin_42209572/article/details/98983741)   
编辑文件参考：[linux 用vi命令的使用以及vi编辑后的后续保存退出等相关命令的使用](https://blog.csdn.net/lv_shijun/article/details/70258554)     

#### 谷歌云上面的操作
出入站规则，3306
静态IP，默认临时
