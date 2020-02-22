UNION 操作符用于合并两个或多个 SELECT 语句的结果集。     
请注意，UNION 内部的 SELECT 语句必须拥有相同数量的列。列也必须拥有相似的数据类型。同时，每条 SELECT 语句中的列的顺序必须相同。     
默认地，`UNION 操作符选取不同的值。如果允许重复的值，请使用 UNION ALL。`        
即如果UNION合并的多表中有多个相同值，UNION只会列出一个，UNION ALL会全部列出。   

#### 参考资料
[SQL UNION 和 UNION ALL 操作符](https://www.w3school.com.cn/sql/sql_union.asp)    
