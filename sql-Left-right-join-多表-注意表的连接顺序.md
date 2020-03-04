多表左/右连接，表的连接顺序也可以影响查询速度  

左连接时，应该把小表放在前面连接  
LEFT JOIN 关键字从左表（table1）返回所有的行，即使右表（table2）中没有匹配。如果右表中没有匹配，则结果为 NULL。    
例子：  
A、B、C三表左连接  
情况1：  
A先和B连接，得到100条记录  
100条记录再和C左连接  
情况2：   
A先和C连接，得到50条记录   
50条记录再和B左连接   

右连接时，把小表放在后面连接   
RIGHT JOIN 关键字从右表（table2）返回所有的行，即使左表（table1）中没有匹配。如果左表中没有匹配，则结果为 NULL。    

#### 参考资料
[SQL LEFT JOIN 关键字](https://www.runoob.com/sql/sql-join-left.html)   
[SQL RIGHT JOIN 关键字](https://www.runoob.com/sql/sql-join-right.html)     