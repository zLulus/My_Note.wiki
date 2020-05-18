sql
```sql
CREATE TABLE database_name.table_name(
   column1 datatype  PRIMARY KEY(one or more columns),
   column2 datatype,
   column3 datatype,
   .....
   columnN datatype,
);
```
例子
```sql
CREATE TABLE main.test_table(
   id int  PRIMARY KEY not null,
   name TEXT not null,
   sex TEXT
);
```

#### 参考资料
[SQLite 数据类型](https://www.runoob.com/sqlite/sqlite-data-types.html)  
[SQLite 创建表](https://www.runoob.com/sqlite/sqlite-create-table.html)     