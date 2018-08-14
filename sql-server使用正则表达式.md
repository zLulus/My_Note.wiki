#### 目标
为数据库创建一个正则表达式函数，供查询使用    
不建议使用函数，能查询到内存里面用代码解决的就用代码解决！！！   
这里的方法仅供参考     

#### 操作
新建sql server项目

定义正则表达式的方法

配置数据库相关信息
连接字符串

数据库版本

右键，发布

##### 使用
```sql
--注意N不能遗漏  
--注意sql里面的"true","false"对应1,0
where dbo.RegexMatch(table.property,N'"title":"[^"]*搜索内容[^"]*"',1)=1    
```

#### 注意事项
1.发布报错：执行 CREATE ASSEMBLY 时失败，因为该程序集是为公共语言用户时的不受支持的版本生成的    
SQL SERVER 2008R2 不支持.net4.0, 需要把项目改成.net3.5 部署成功了   

2.执行sql报错：禁止在 .NET Framework 中执行用户代码。启用 "clr enabled" 配置选项   
执行：
```sql
exec sp_configure 'show advanced options', '1';
go
reconfigure;
go
exec sp_configure 'clr enabled', '1'
go
reconfigure;
exec sp_configure 'show advanced options', '1';
go
```
参考资料：https://blog.csdn.net/heshengfen123/article/details/3597125

#### 参考资料
http://lmwlove.com/ac/ID808
http://www.cnblogs.com/colder/p/3796864.html
https://bbs.csdn.net/topics/390970199

#### 其他——PATINDEX
```sql
where PATINDEX(N'[^"]湿地[^"]', table.property)>=1
```
这里是通配符匹配    
https://docs.microsoft.com/en-us/sql/t-sql/functions/patindex-transact-sql?view=sql-server-2017   
返回的是匹配的位置序号，不匹配返回0，判断序号>=1，即匹配     