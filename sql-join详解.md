## inner join(等值连接) 
默认join方式，如果不加修饰词
只返回两个表中联结字段相等的行

## left join(左连接) 
返回包括左表中的所有记录和右表中联结字段相等

## right join(右连接)
与左连接相反

## full join(全连接)
返回左表和右表中的所有行。当某行在另一个表中没有匹配行时，则另一个表的选择列表列包含空值。      
即左连接、右连接结果的合并   

## 非等连接
使用等值以外的条件来匹配左、右两个表中的行
```sql
select A.c1,B.c2 from A join B on A.c3 != B.c3;
```

## 技巧
[sql Left right join 多表 注意表的连接顺序](https://github.com/zLulus/My_Note/wiki/sql-Left-right-join-%E5%A4%9A%E8%A1%A8-%E6%B3%A8%E6%84%8F%E8%A1%A8%E7%9A%84%E8%BF%9E%E6%8E%A5%E9%A1%BA%E5%BA%8F)