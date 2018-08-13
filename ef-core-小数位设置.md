```
[Column(TypeName = "decimal(18, 2)")]
==
builder.Property(a => a.RechargeMoney).HasColumnType("decimal(18, 2)");
```
HasColumnType是指定字段类型
HasColumnName是指定表字段名
	比如说你的属性名字叫Name,但是你喜欢表字段名全是小写,所以HasColumnName("name")
	builder.Property(a => a.IsNotPush).HasColumnName("IsThird");