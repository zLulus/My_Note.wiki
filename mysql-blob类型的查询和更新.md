摘抄自[mysql blob类型转string的sql处理方式](https://blog.csdn.net/WillDic/article/details/87934257)

查询
```sql
select CONVERT (columnName USING utf8) AS CONTENT from tableName;
```
新增
```sql
INSERT INTO tableName(columnName ) VALUES (cast('<p>中文英文html</p>'as char));
```
更新
```sql
update tableName set columnName =cast('<p>中文英文html</p>'as char);
```
