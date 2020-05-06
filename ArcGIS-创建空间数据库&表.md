## 创建空间数据库
打开ArcMap 10.1   
![1](https://user-images.githubusercontent.com/19277908/78862726-91ffe000-7a27-11ea-8b4e-c9e35fe751c5.png)   
连接数据库   
![2](https://user-images.githubusercontent.com/19277908/78862730-94fad080-7a27-11ea-8119-2ff7254c0a52.png)   
![3](https://user-images.githubusercontent.com/19277908/78862734-962bfd80-7a27-11ea-8b5e-e3b2da558676.png)  
![4](https://user-images.githubusercontent.com/19277908/78862757-a0e69280-7a27-11ea-8013-daaf82abc0ed.png)   
右键数据库，`Enable Geodatabase`   
![5](https://user-images.githubusercontent.com/19277908/78862765-a217bf80-7a27-11ea-8c51-b6c2facba0af.png)   
弹窗，选择授权文件`sever10.1.ecp`（根据arcmap版本不同而不同），完成空间数据库的创建    
![TIM图片20200506154118](https://user-images.githubusercontent.com/19277908/81149068-0f2f5e00-8fb0-11ea-9b0b-a968d5a00c38.png)     
![TIM图片20200506153655](https://user-images.githubusercontent.com/19277908/81149100-22422e00-8fb0-11ea-99ce-207eda230956.png)    

## 创建空间数据表
1.注册成空间数据表   
打开数据库的表列表，右键需要改为空间数据表的表  
选择`Manage`-`Register with Geodatabase`   
![6](https://user-images.githubusercontent.com/19277908/78862766-a2b05600-7a27-11ea-8d52-582d6dd8900b.png)   
选择arcgis的唯一标志，必须为数字型自增长id，可以不为主键   
![7](https://user-images.githubusercontent.com/19277908/78862767-a348ec80-7a27-11ea-8ec8-9a7d890779eb.png)   
2.设置坐标系  
右键，`Properties`   
![8](https://user-images.githubusercontent.com/19277908/78862768-a3e18300-7a27-11ea-89d6-9dd53eab7389.png)  
设置坐标系   
![9](https://user-images.githubusercontent.com/19277908/78862786-ae038180-7a27-11ea-88f4-535ec854aab9.png)   
3.设置几何类型   
![10](https://user-images.githubusercontent.com/19277908/78862791-b065db80-7a27-11ea-860f-c6fca1ea4966.png)   

## 查看
查看空间数据表   
![11](https://user-images.githubusercontent.com/19277908/78862794-b0fe7200-7a27-11ea-981f-5cdbf80fe9e1.png)   
查看数据库，生成了arcgis的系统表   
![12](https://user-images.githubusercontent.com/19277908/78862797-b22f9f00-7a27-11ea-941e-c3c54f1861f1.png)   
至此，可以录入空间数据了    

## 注意事项
#### 创建新的数据库
如果不同的地区需要不同的数据库（不同的空间坐标系），则新建的数据库需要重复以上步骤        
如果是db first，从原数据库新建数据库有两种选择：        
1.备份、还原到新的数据库，并删除arcgis相关表    
如果不删除arcgis相关表，使用ArcMap连接数据库会失败，因为ArcMap不能识别该数据库的空间信息（数据库名变化）  
另外，空间表需要删除了重建，因为其坐标系已经被设置    
注意空间表的约束，如果坐标系不同也要修改     
![841154F2-7D66-407d-B095-E618A41961D3](https://user-images.githubusercontent.com/19277908/80349403-c980e000-88a1-11ea-90fb-242e7786f5e5.png)     
arcgis相关表包括以`GDB_`、`SDE_`、`i`开头的表     
2.使用sql新建数据库     
#### OBJECTID自增长的问题     
OBJECTID设置为空间表主键后，并没有设置成自增长，这样录入数据的时候会报错    
如果需要自增长，需要手动编辑一次    
[SQL Server 2008|2012 阻止保存要求重新创建表的更改](https://www.cnblogs.com/atree/p/SQL_SERVER_2008_Table_Changes.html)    

## 报错
Arcmap连接数据库时报错：Failed to connect the specified server.     
![B9350782-80ED-4c30-9868-56DD5359F6B1](https://user-images.githubusercontent.com/19277908/81148427-d80c7d00-8fae-11ea-8006-d7e65b4ac64d.png)     
在确定数据库连接有效的情况下（Navicat连接成功），是因为Arcmap不识别这个空间数据库的空间信息，删除Arcgis相关表，将其变成一个普通数据库即可     