## 使用的库
```
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.SqlServer.NetTopologySuite
geoJson序列化的库
```

## startup

## 新增/修改数据
点

线

面

## 查询数据
#### 概念
GepJSON:一种地理数据的描述格式。GeoJSON可以描述的对象包括：几何体，要素和要素集。([相关资料](https://blog.csdn.net/zxc13552314286/article/details/79608133))   
WKT(Well-known text):一种文本标记语言，用于表示矢量几何对象、空间参照系统及空间参照系统之间的转换。它的二进制表示方式，亦即WKB(well-known-binary)则胜于在传输和在数据库中存储相同的信息。该格式由开放地理空间联盟(OGC)制定。WKT可以表示的几何对象包括：点，线，多边形，TIN（不规则三角网）及多面体。([相关资料](https://blog.csdn.net/mwp5212/article/details/77448008))    
点

线

面

## 计算
#### 计算点与点之间的距离
#### 点是否包含在面以内

#### 示例代码
https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNetCore/CoreWebsite/Controllers/SqlServerUseGeometryController.cs

#### 参考资料
https://docs.microsoft.com/zh-cn/ef/core/modeling/spatial   
https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/spatial-types-geometry-transact-sql?view=sql-server-2017    