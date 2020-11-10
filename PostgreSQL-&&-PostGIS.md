数据库为`PostGIS`，使用引擎为`npgsql`
官方网站
[PostgreSQL](https://www.postgresql.org/)
[PostGIS](https://postgis.net/)
[npgsql](https://www.npgsql.org/)
三者关系是

## 查询整表的范围Extent
```sql
SELECT ST_Extent(geom)::varchar as table_extent FROM tableName;
```
返回结果   
```
BOX(35307504.5269217 3330334.18584413,35490036.5589796 3480141.43829077)
```
这里将`box2d`对象转换为字符串后，自行处理（比如正则表达式）    
#### 参考资料  
[Bounding box for PostGIS table](https://gis.stackexchange.com/questions/14948/bounding-box-for-postgis-table)    
[ST_Extent](http://www.postgis.net/docs/ST_Extent.html)    
[box2d](https://postgis.net/docs/box2d_type.html)   

