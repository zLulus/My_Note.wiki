[SuperMap iObjects .NET数据结构脑图](http://naotu.baidu.com/file/fbe29e7316147eb6d13d6c254c65742b?token=af4ce09728906aae)    

SQL Server/Mysql中，一个空间数据源对应一个数据库，一个数据集对应该数据库中的一个表    
srid:可能1.来自超图的系统表,2.每张业务表有一个srid    
shapetype:来自超图的系统表      
fullextent:数据范围（最大/小 X/Y、面积等等），可以用超图sdk查询，数据库的空间数据函数查询，无果则自己取数据查询    
smID：超图系统字段，唯一标识，arcgis里面则是OBJECTID    