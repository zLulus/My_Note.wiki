#### HasColumnType
HasColumnType是指定字段类型
```C#
[Column(TypeName = "decimal(18, 2)")]
public decimal Money { get; set; }
等同于
builder.Property(a => a.Money).HasColumnType("decimal(18, 2)");
```
#### HasColumnName
HasColumnName是指定表字段名    
比如说你的属性名字叫Money,但是你喜欢表字段名全是小写,所以HasColumnName("money")    
```C#
builder.Property(a => a.Money).HasColumnName("money");
```