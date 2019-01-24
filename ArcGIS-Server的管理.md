ArcGIS Server支持多个图层一次性发布、统一管理设置，GeoServer只能一次发布一个图层、逐一管理设置   
支持GeoServer支持的服务类型和arcgis的服务类型     

## 后台管理页面
1、Manager：管理    
2、Services Directory：查看     
![1](https://user-images.githubusercontent.com/19277908/51650370-cc1bc800-1fc2-11e9-96ef-697beef06c51.png)     

## Services Directory
![2](https://user-images.githubusercontent.com/19277908/51650371-cc1bc800-1fc2-11e9-9815-48aa002ce742.png)    
登录后可能会出现更多服务，根据服务的权限设置    
![3](https://user-images.githubusercontent.com/19277908/51650372-ccb45e80-1fc2-11e9-9f35-2cde5199f12d.png)   
![4](https://user-images.githubusercontent.com/19277908/51650373-ccb45e80-1fc2-11e9-9a99-3c16605934f3.png)    
点击服务进入，有详细信息   
Layers表示第一个图层是Cities，第二个图层是Continent…    
![5](https://user-images.githubusercontent.com/19277908/51650374-cd4cf500-1fc2-11e9-9498-e66e0ecedbd5.png)     

## Manager 
#### 登录   
账号是arcgisadmin（小写），密码是安装时设置的密码     
第一次登录需要建立站点        
![6](https://user-images.githubusercontent.com/19277908/51650423-06856500-1fc3-11e9-8eef-38e21829c5c3.png)       
#### 总览：站点      
目录、配置存储：设置XXX文件存放位置       
![7](https://user-images.githubusercontent.com/19277908/51650424-071dfb80-1fc3-11e9-9537-0470a73e8272.png)       
#### 集群、计算机     
用于不同电脑协同作业，比如数据有几十个T时，一台电脑无法完成任务     
![8](https://user-images.githubusercontent.com/19277908/51650425-071dfb80-1fc3-11e9-8c87-b62a58d0910c.png)    
#### 扩展    
用于扩展arcgis没有的、自己需要的功能     
![9](https://user-images.githubusercontent.com/19277908/51650426-071dfb80-1fc3-11e9-9b3a-4af3537987f2.png)     
#### 服务
![10](https://user-images.githubusercontent.com/19277908/51650497-6976fc00-1fc3-11e9-88e6-42fb51e24a6f.png)   
![11](https://user-images.githubusercontent.com/19277908/51650499-6a0f9280-1fc3-11e9-80c1-0275d68d0236.png)    
站点（根）是平时管理服务常用的一级，发布的服务显示、管理的地方   
System和Utilities是底层服务    
点开某个服务    
![12](https://user-images.githubusercontent.com/19277908/51650500-6a0f9280-1fc3-11e9-986e-f21f4a53a587.png)    
#### 参数
集群设置    
抗锯齿、文本抗锯齿：对出图有影响，不设置抗锯齿，图像放大后锯齿明显  
属性部分类似GeoServer    
![13](https://user-images.githubusercontent.com/19277908/51650501-6a0f9280-1fc3-11e9-8e42-8e0d6ee17c47.png)    
#### 功能
选择并配置功能可以选择发布的服务类型    
URL可以指定服务访问的URL     
比如：
```
http://localhost:6080/arcgis/services/demo/MapServer/wmsserver?   请求WMS服务   
http://localhost:6080/arcgis/rest/services/demo/MapServer/wmsserver?   
```
![14](https://user-images.githubusercontent.com/19277908/51650502-6aa82900-1fc3-11e9-9c56-f479c8fa4e51.png)     
#### 池化
防止一个PC挂掉影响其他PC的工作     
![15](https://user-images.githubusercontent.com/19277908/51650503-6aa82900-1fc3-11e9-93a5-1d00caa290a3.png)    
#### 缓存  
3种方案：
```
1、不缓存，每次都动态生成；
2、按需创建切片（客户端请求，服务器第一次生成，保存缓存，之后同样的请求返回生成好的切片）；
3、预先生成所有切片，保存到指定目录下
```
![16](https://user-images.githubusercontent.com/19277908/51650504-6aa82900-1fc3-11e9-9072-b05c5c3eaa39.png)   
![17](https://user-images.githubusercontent.com/19277908/51650508-6b40bf80-1fc3-11e9-9b79-11c4119351ea.png)     
#### 安全性
由角色、用户两部分组成，角色决定权限，用户指定角色      
![18](https://user-images.githubusercontent.com/19277908/51650588-cc689300-1fc3-11e9-83c1-9fc9a4de09a6.png)    
1.角色     
新增、编辑、删除角色    
![19](https://user-images.githubusercontent.com/19277908/51650589-cc689300-1fc3-11e9-90e8-68404f2dcfaa.png)    
重点是角色类型   
![20](https://user-images.githubusercontent.com/19277908/51650590-cd012980-1fc3-11e9-8b89-99fba2f9f46c.png)     
2.用户    
新增用户、修改删除用户    
内容：账号、密码、用户角色设定    
一个用户可以有多重角色    
![21](https://user-images.githubusercontent.com/19277908/51650592-cd012980-1fc3-11e9-8d37-ae973c9e69f1.png)   
![22](https://user-images.githubusercontent.com/19277908/51650593-cd012980-1fc3-11e9-82a3-63ec23d175e5.png)   
![23](https://user-images.githubusercontent.com/19277908/51650594-cd99c000-1fc3-11e9-85f8-3b766da2b981.png)    
为每个服务设定安全性  
点击服务的锁状图标，设置其访问权限    
锁住表示私有，没锁表示公共    
![24](https://user-images.githubusercontent.com/19277908/51650596-cd99c000-1fc3-11e9-823f-ab233f56c52f.png)   
![25](https://user-images.githubusercontent.com/19277908/51650597-ce325680-1fc3-11e9-8719-08a779708b13.png)   

