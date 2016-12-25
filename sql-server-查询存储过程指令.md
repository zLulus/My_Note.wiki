Sp_helptext     PROCEDUREName

## 例子
创建存储过程
```sql
CREATE PROCEDURE SelectFromBitTable
AS
BEGIN
	select pkid,isdelete from BitTable
END
```
查询该存储过程
```sql
sp_helptext SelectFromBitTable
```