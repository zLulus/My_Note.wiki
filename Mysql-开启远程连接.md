登录远程服务器    
运行`MySQL x.x Command Line Client`，输入密码   
分别执行下面三个语句    
```sql
use mysql
update user set host = '%' where user = 'root';
FLUSH PRIVILEGES;
```
不需要重启MySQL服务   
查询语句
```sql
select host,user from user;
```
执行结果如图    
![_EKD@_3OHP2N05TDF7D$IFT](https://user-images.githubusercontent.com/19277908/95648571-e9802500-0b0a-11eb-8660-1803b7b524e0.png)    

#### 参考资料
[mysql开启远程连接](https://www.cnblogs.com/vathena/p/4012399.html)    