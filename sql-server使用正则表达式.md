#### 目标
为数据库创建一个正则表达式函数，供查询使用
不建议使用函数，能查询到内存里面用代码解决的就用代码解决！！！
这里的方法仅供参考

#### 

#### 参考资料

#### 其他——PATINDEX
```
where PATINDEX(N'[^"]湿地[^"]', table.property)>=1
```
这里是通配符匹配    
https://docs.microsoft.com/en-us/sql/t-sql/functions/patindex-transact-sql?view=sql-server-2017   
返回的是匹配的位置序号，不匹配返回0，判断序号>=1，即匹配     