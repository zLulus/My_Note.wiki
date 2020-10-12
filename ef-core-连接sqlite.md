引用
```
Microsoft.EntityFrameworkCore.Sqlite
Microsoft.EntityFrameworkCore.Design
```

使用`Navicat`创建sqlite数据库    
![QQ图片20200412200947](https://user-images.githubusercontent.com/19277908/79068485-d1fde600-7cf9-11ea-822d-8afe09d0cb9d.png)    

创建上下文
```C#
public class RegionTreeDbContext : DbContext
{
	private string connectionString;
	public DbSet<RegionTree> Regions { get; set; }

	public RegionTreeDbContext(string connectionString)
	{
		this.connectionString = connectionString;
	}

	protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
	{
		optionsBuilder.UseSqlite(connectionString);
	}
}
```

查询数据
```C#
private static string connectionString = @"Data Source=your path\your db.db";
public void Query()
{
	//ef core sqlite 使用
	using(RegionTreeDbContext db=new RegionTreeDbContext(connectionString))
	{
		var region = db.Regions.FirstOrDefault();
	}
}
```

#### 示例代码
[QueryTree](https://github.com/zLulus/NotePractice/tree/dev3/Console/CodeLibraryForDotNetCore/QueryTree)

#### 参考资料
[.Net Core EF Core之Sqlite使用及部署](https://www.cnblogs.com/anech/p/6873385.html)    