以SQL Server为例，查询字段是否存在，如果不存在，则新增字段
```sql
IF NOT EXISTS (
SELECT
    *
FROM
    syscolumns
WHERE
    id = object_id('[dbo].[Table_Name]')
    AND  name = 'Column_Name')
ALTER TABLE [dbo].[Table_Name]
ADD Column_Name VARCHAR(50)
GO
```