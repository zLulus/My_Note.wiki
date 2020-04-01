WKT格式
```sql
SELECT ST_AsText(g) FROM geom;
```
WKB格式
```sql
SELECT ST_AsBinary(g) FROM geom;
```

#### 参考资料
[11.4.8 Fetching Spatial Data](https://dev.mysql.com/doc/refman/8.0/en/fetching-spatial-data.html)