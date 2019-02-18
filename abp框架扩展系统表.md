以OrganizationUnit为例，进行扩展，加入IsUse属性    
1.创建一个新类，比如ExtendedOrganizationUnit，继承OrganizationUnit     
```C#
public class ExtendedOrganizationUnit: OrganizationUnit
{
    public bool IsUse { get; set; }
}
```
2.把ExtendedOrganizationUnit添加到DbContext里     
```C#
public virtual DbSet<ExtendedOrganizationUnit> ExtendedOrganizationUnits { get; set; }
```
3.使用ef code first迁移命令    
```
add-migration add_ExtendedOrganizationUnit_table
update-database
```
成功    

#### 参考资料
https://stackoverflow.com/questions/51132552/extending-an-entity-and-using-irepository    