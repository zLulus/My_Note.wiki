以`geometry`为例，`geography`类似
# 基础功能
## 创建空间表
`GeogCol1`是几何图形`geometry`，`GeogCol2`是根据`GeogCol1`计算表达式
```sql
CREATE TABLE SpatialTable   
    ( id int IDENTITY (1,1),  
    GeomCol1 geometry,   
    GeomCol2 AS GeomCol1.STAsText() );  
```

## 录入数据
```sql
INSERT INTO SpatialTable (GeomCol1)  
VALUES (geometry::STGeomFromText('LINESTRING (100 100, 20 180, 180 180)', 0));  
  
INSERT INTO SpatialTable (GeomCol1)  
VALUES (geometry::STGeomFromText('POLYGON ((0 0, 150 0, 150 150, 0 150, 0 0))', 0));  

--也可以带srid
INSERT INTO SpatialTable (GeomCol1)  
VALUES (geometry::STGeomFromText('LINESTRING (100 100, 20 180, 180 180)', 4326));  
  
INSERT INTO SpatialTable (GeomCol1)  
VALUES (geometry::STGeomFromText('POLYGON ((0 0, 150 0, 150 150, 0 150, 0 0))', 4326));  
```
[OGC静态方法 STGeomFromText](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stgeomfromtext-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)将WKT字符串转换为geometry实例

## 计算面积
```sql
DECLARE @g geometry;  
SET @g = geometry::STGeomFromText('POLYGON((0 0, 3 0, 3 3, 0 3, 0 0),(2 2, 2 1, 1 1, 1 2, 2 2))', 0);  
SELECT @g.STArea();  
```
```sql
--查询数据库记录以计算面积
DECLARE @g geometry;  
SELECT @g = GeomCol1 FROM SpatialTable WHERE id = 2;  
SELECT @g.STArea();  
```

## 转WKB
```sql
DECLARE @g geometry;  
SET @g = geometry::STGeomFromText('LINESTRING(0 0, 2 3)', 0);  
SELECT @g.STAsBinary();  
```
[STAsBinary（geometry 数据类型）](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stasbinary-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 转WKT
```sql
DECLARE @g geometry;  
SET @g = geometry::STGeomFromText('LINESTRING(0 0, 2 3)', 0);  
SELECT @g.STAsText();  
```
[STAsText（geometry 数据类型）](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stastext-geometry-data-type?view=sql-server-ver15&STAsText%EF%BC%88geometry%20%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%EF%BC%89)

# 拓扑计算
## 查询交集
```sql
DECLARE @geom1 geometry;  
DECLARE @geom2 geometry;  
DECLARE @result geometry;  
  
SELECT @geom1 = GeomCol1 FROM SpatialTable WHERE id = 1;  
SELECT @geom2 = GeomCol1 FROM SpatialTable WHERE id = 2;  
SELECT @result = @geom1.STIntersection(@geom2);  
SELECT @result.STAsText();  
```
[STIntersection](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stintersection-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 计算是否包含
```sql
DECLARE @g geometry;  
DECLARE @h geometry;  
DECLARE @p geometry;  
SET @g = geometry::STGeomFromText('POLYGON((0 0, 2 0, 2 2, 0 2, 0 0))', 0);  
SET @h = geometry::STGeomFromText('POINT(1 1)', 0);  
SET @p = geometry::STGeomFromText('POINT(5 5)', 0);  
SELECT @g.STContains(@h);  
SELECT @g.STContains(@p);  
```
[STContains](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stcontains-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 查询是否相交
```sql
DECLARE @g geometry;  
DECLARE @h geometry;  
DECLARE @l geometry;  
DECLARE @l2 geometry;  
DECLARE @p geometry;  
DECLARE @p2 geometry; 
SET @g = geometry::STGeomFromText('LINESTRING(0 2, 2 0)', 0);  
SET @h = geometry::STGeomFromText('LINESTRING(0 0, 2 2)', 0);  
SET @l = geometry::STGeomFromText('LINESTRING(0 0, 1 1)', 0);  
SET @l2 = geometry::STGeomFromText('LINESTRING(0 0, 1 1.5)', 0);
SET @p = geometry::STGeomFromText('POLYGON((0 0, 2 0, 2 2, 0 2, 0 0))', 0);  
SET @p2 = geometry::STGeomFromText('POLYGON((0 0, 1 0, 1 1, 0 1, 0 0))', 0);  
SELECT @g.STCrosses(@h);  --1
SELECT @g.STCrosses(@l);  --0
SELECT @g.STCrosses(@l2);  --1
SELECT @h.STCrosses(@p);  --0
SELECT @h.STCrosses(@p2);  --1
```
[STCrosses](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stcrosses-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 计算差集
```sql
DECLARE @g geometry;  
DECLARE @h geometry;  
SET @g = geometry::STGeomFromText('POLYGON((0 0, 0 2, 2 2, 2 0, 0 0))', 0);  
SET @h = geometry::STGeomFromText('POLYGON((1 1, 3 1, 3 3, 1 3, 1 1))', 0);  
SELECT @g.STDifference(@h).ToString();  --POLYGON ((0 0, 2 0, 2 1, 1 1, 1 2, 0 2, 0 0))
SELECT @h.STDifference(@g).ToString();  --POLYGON ((2 1, 3 1, 3 3, 1 3, 1 2, 2 2, 2 1))
```
[STDifference](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stdifference-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 计算二者是否相连
```sql
DECLARE @g geometry;  
DECLARE @h geometry;  
SET @g = geometry::STGeomFromText('LINESTRING(0 2, 2 0, 4 2)', 0);  
SET @h = geometry::STGeomFromText('POINT(1 1)', 0);  
SELECT @g.STDisjoint(@h);  
```
[STDisjoint](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stdisjoint-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

## 计算最短距离
```sql
DECLARE @g geometry;  
DECLARE @h geometry;  
SET @g = geometry::STGeomFromText('POLYGON((0 0, 2 0, 2 2, 0 2, 0 0))', 0);  
SET @h = geometry::STGeomFromText('POINT(10 10)', 0);  
SELECT @g.STDistance(@h); 
```
[STDistance](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stdistance-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)

# 其他功能
| 名称 | 功能 | 链接 |
| ------ | ------ | ------ |
| STBoundary | 计算边界 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stboundary-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) |   
| STBuffer | 计算缓冲区 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stbuffer-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) | 
| STCentroid | 查询几何中心 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stcentroid-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) | 
| STConvexHull | 获得凸包 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stconvexhull-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) | 
| STCurveToLine | 获得圆弧线段的多边形近似值 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stcurvetoline-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) |    
| STEndpoint | 获得终点 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stendpoint-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) |    
| STEnvelope | 获得最小轴对齐边界矩形 | [链接](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/stenvelope-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010) |  
以上并非全部方法，部分方法未列出    

#### 参考资料
[空间类型 - geography](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geography/spatial-types-geography?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    
[空间类型 - geometry (Transact-SQL)](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/spatial-types-geometry-transact-sql?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    