在ArcMap中加载数据（图层）报错：
```
请使用 MakeValid 将该实例转换为有效实例。请注意，MakeValid 可能导致几何图形实例的点轻微移动。
```

报错原因：geometry 实例无效

执行sql
```sql
update tableName set SHAPE=SHAPE.MakeValid() where ...
```

#### 参考资料
[MakeValid（geometry 数据类型）](https://docs.microsoft.com/zh-cn/sql/t-sql/spatial-geometry/makevalid-geometry-data-type?view=sql-server-ver15&WT.mc_id=DT-MVP-5003010)