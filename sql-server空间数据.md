## 空间数据类型
SQL Server 支持两种空间数据类型： `geometry` 数据类型和 `geography` 数据类型。
Geometry 类型表示欧几里得（平面）坐标系中的数据。   
geometry 数据类型支持平面或欧几里得（平面球）数据。 geometry 数据类型符合开放地理空间联盟 (OGC) 的 SQL 简单特征规范 1.1.0 版 并符合 SQL MM（ISO 标准）。    
Geography 类型表示圆形地球坐标系中的数据。   

## 空间数据对象
geometry 和 geography 数据类型支持十六种空间数据对象或实例类型。 但是，这些实例类型中只有十一种 “可实例化”    
 geometry 和 geography 数据类型的十种可实例化类型为 Point、 MultiPoint、 LineString、 CircularString、 MultiLineString、 CompoundCurve、 Polygon、 CurvePolygon、 MultiPolygon和 GeometryCollection。 geography 数据类型有一个附加可实例化类型：FullGlobe 。     
geometry 和 geography 类型的子类型分为`简单类型`和`集合类型`。    
简单类型包括：   
```
Point
LineString
CircularString
CompoundCurve
多边形
CurvePolygon
```
集合类型包括：   
```
MultiPoint
MultiLineString
MultiPolygon
GeometryCollection
```

#### 相关操作
[geometry创建、构造和查询几何图形实例](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/create-construct-and-query-geometry-instances?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    
[geography](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/create-construct-and-query-geography-instances?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    
[为 Nearest Neighbor 查询空间数据](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/query-spatial-data-for-nearest-neighbor?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    

#### 参考资料
[空间数据 (SQL Server)](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/spatial-data-sql-server?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)     
[空间数据类型概述](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/spatial-data-types-overview?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)      