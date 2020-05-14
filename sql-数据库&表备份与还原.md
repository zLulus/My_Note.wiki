#### 备份还原数据库
使用sql备份数据库
```sql
--需要该bak文件已存在
backup database Test to disk='D:/Test.bak'
```
还原数据库
```sql
restore database Test from disk='D:/Test.bak'
```

#### 备份数据表
```sql
--TableA_20xxxxxx被自动创建
select * into TableA_20xxxxxx from TableA
```

#### 参考资料
[SQL语句备份和还原数据库](https://www.cnblogs.com/sheldormhh/p/6709593.html)      
[SQL备份表数据](https://blog.csdn.net/qq_33172029/article/details/82049677)   