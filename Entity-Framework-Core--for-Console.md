#### 包
```
Microsoft.EntityFrameworkCore
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
```

#### DbContext
```C#
public class WebCrawlerDbContext : DbContext
{
    public DbSet<TableName> YourTable { get; set; }


    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(@"Server=; Database=DbName; User ID=sa; Password=;");
    }
}
```
迁移
```
add-migration xxx
update-database
```

#### 使用
```C#
using (var context = new WebCrawlerDbContext())
{
    //do something
    context.SaveChanges();
}
```

#### 参考资料
[Getting Started With Entity Framework Core - Console](https://www.learnentityframeworkcore.com/walkthroughs/console-application)