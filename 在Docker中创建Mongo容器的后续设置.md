后续设置包括设置数据库管理员账号密码、创建业务数据库以及设置账户密码       
需要注意的是，在创建Mongo容器后，需要映射到本机     
![1](https://user-images.githubusercontent.com/19277908/58775851-1a675600-85b7-11e9-96aa-4ed7393b2262.png)   

以管理员身份打开powershell   
先切换到mongdo bash    
```cmd
# `docker exec -it mongo bash`中的`mongo`是容器名
docker exec -it mongo bash
mongo
```
![3](https://user-images.githubusercontent.com/19277908/58775855-1affec80-85b7-11e9-87c0-dfc4148b1cf0.png)    
切换到admin数据库    
```cmd
use admin
```
创建admin用户   
```cmd
db.createUser({user: "mongo-admin",pwd: "passw0rd",roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]})
db.createUser({user: "mongo-root",pwd: "passw0rd",roles: [ { role: "root", db: "admin" } ]})
```
使用Navicat创建一个数据库`db`  
为指定数据库db创建用户   
```cmd
use db
db.createUser({user: "my-user",pwd: "passw0rd",roles: [ { role: "readWrite", db: "db" } ]})
```
结果如下    
![2](https://user-images.githubusercontent.com/19277908/58775852-1a675600-85b7-11e9-8bc5-89a52b5f0663.png)    

#### 参考资料
[MongoDB: Create User – For Database, Admin, Root](https://www.shellhacks.com/mongodb-create-user-database-admin-root/)