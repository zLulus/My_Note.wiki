```sql
SELECT *
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'tableName'
ORDER BY ORDINAL_POSITION
```

或者
```sql
sp_Columns 'GBZ_JCSJ_GBZNTGD'
```

#### 参考资料
[Get Table information (Column Name, Data Type) in SQL Server](https://www.jitendrazaa.com/blog/sql/sqlserver/get-table-information-column-name-data-type-in-sql-server/)