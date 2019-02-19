如果涉及多个项目，注意保持DbContext所在项目和启动项目关于数据库的包引用版本一致   
注意设置不同的DbContext迁移文件目录不同     
1.Enable-migrations     
```
EntityFrameworkCore\Enable-migrations –ContextTypeName:Namespace.TestDbContext1 –MigrationDirectory:MigrationDirectory1 
EntityFrameworkCore\Enable-migrations –ContextTypeName:Namespace.TestDbContext2 –MigrationDirectory:MigrationDirectory2 
```
2.Add-Migration     
```
EntityFrameworkCore\Add-migration migration_name -Context TestDbContext1 -OutputDir MigrationDirectory1
```
3.update-database    
#### 参考资料
https://www.tutorialspoint.com/entity_framework/entity_framework_multiple_dbcontext.htm   
https://www.codeproject.com/tips/801628/code-first-migration-in-multiple-dbcontext  
https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/powershell     