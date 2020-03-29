关于导入数据建表以及smregister的问题，是：     
数据集名称和实际表名不是一个概念，二者通过smregister表建立联系，SmDatasetName是数据集名称，SmTableName是实际表名    

会出现两种情况：    
1.原数据源（数据集名称为A），在smregister表中存在数据集A的记录，则根据SmTableName进行（覆盖、追加）操作     
2.原数据源（数据集名称为A），smregister不存在数据集A的记录，则新增一条记录，自动在数据库生成表名为SmTableName的表（SmTableName名称由超图设定），并录入数据源的数据     

所以有两种管理数据源的方法：    
1.手动建表A、建smregister记录    
保证表名与smregister表中的`SmTableName`一致（比如SmTableName=A），并且使用`SmDatasetName`进行数据录入，则数据会录入实际表名为A的表中     
即实际表名为SmTableName的字段值，在代码中使用SmDatasetName（数据集名称）的字段值    
注意手动建表A，需要建立超图相关字段，不同的空间数据类型有不同的字段，详情看[这里](http://support.supermap.com.cn/DataWarehouse/WebDocHelp/iServer/appendix/systemfield.htm)     
`不能手动修改超图的这些系统字段`，其他字段可以修改    
2.让超图来管实际表名（SmTableName），自己只使用SmDatasetName     
则实际表名不受开发者控制     
