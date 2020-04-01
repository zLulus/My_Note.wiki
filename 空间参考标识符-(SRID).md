空间参考标识符 (SRID) 是与特定坐标系、容差和分辨率关联的唯一标识符。

SRID 的填充方式及其所示含义取决于存储数据所用的数据库。目前有多种公认的标准 SRID，例如欧洲石油测绘组 (EPSG) 定义的 SRID。某些数据库和空间类型（如 PostgreSQL 中的 PostGIS 几何或 SQL Server 中的地理类型）使用预定义的 EPSG 代码子集，只可使用具有这些 SRID 的空间参考。其他情况下（如 Oracle、PostgreSQL、IBM DB2 和 Informix 中的 ST_Geometry 类型）可使用具有 Esri 定义的 SRID 的空间参考。

#### 参考资料
[什么是 SRID？](https://desktop.arcgis.com/zh-cn/arcmap/10.3/manage-data/using-sql-with-gdbs/what-is-an-srid.htm)   
[空间引用标识符 (SRID)](https://docs.microsoft.com/zh-cn/sql/relational-databases/spatial/spatial-reference-identifiers-srids?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)    

