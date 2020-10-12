Grant(分配权限)和Revoke(回收权限)   

# Grant
Grant可以把指定的权限分配给特定的用户，如果这个用户不存在，则会创建一个用户    

命令格式      
```sql
grant 权限 on 数据库名.表名 to 用户名@登陆方式 identified by 'password1';
--eg.
grant select,insert,update,delete on auth.* to user1@localhost identified by 'password';
```
权    限:select,insert,update,delete,drop,index,all,privileges(表示赋予用户全部权限跟all一样)     
数据库  :当数据库名称.表名称被*.*代替，表示用户拥有操作mysql上所有数据库所有表的权限            
登陆方式:即用户地址,可以是localhost，也可以是ip地址、机器名字、域名.也可以用'%'表示从任何地址连接         
'password'：可以为空，但是为空这表示只能从本地登陆，建议不能为空       

# Revoke 
revoke的作用则是回收授于用户的权限
命令格式为： 
```sql
revoke 权限 on 数据库名.表名 from 用户名@登陆方式；
```
