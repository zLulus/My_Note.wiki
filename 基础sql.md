## 数据定义
Create Table,Alter Table,Drop Table, Craete/Drop Index等
```sql
CREATE TABLE Student(
ID NUMBER PRIMARY KEY,
NAME VARCHAR2(50) NOT NULL);//建表
```
```sql
CREATE VIEW view_name AS
Select * FROM Table_name;//建视图
```
```
Create UNIQUE INDEX index_name ON TableName(col_name);//建索引
```

## 数据操纵
select,insert,update,delete
```sql
INSERT INTO tablename (column1,column2,…) values(exp1,exp2,…);//插入
```
```sql
UPDATE tablename SET name=’zang 3’where condition;//更新数据
```
```sql
DELETE FROM Tablename WHERE condition;//删除
```

## 数据控制
grant && revoke      
[SQL之Grant(分配权限)和Revoke(回收权限)](https://github.com/zLulus/My_Note/wiki/SQL%E4%B9%8BGrant(%E5%88%86%E9%85%8D%E6%9D%83%E9%99%90)%E5%92%8CRevoke(%E5%9B%9E%E6%94%B6%E6%9D%83%E9%99%90))