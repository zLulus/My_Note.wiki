## 简介
GeoServer是一个功能齐全,遵循OGC开放标准的开源WFS-T和WMS服务器。利用Geoserver可以把数据作为maps/images来 发布(利用WMS来实现)也可以直接发布实际的数据(利用WFS来实现),同时也提供了修改，删除和新增的功能(利用WFS-T)。

## 准备
```
Tomcat:Web服务器(安装部署见服务器部分)   Web服务器
GeoServer:Web服务app，GIS服务器                  GIS服务器，Web应用程序
JDK:GeoServer用Java开发，支持GeoServe        桌面消费者
```
tomcat和GeoServer位数需要对应，要么全部32bit，要么全部64bit   
OpenLayers是GIS的JS库，Web消费    

## GeoServer下载
官网：http://geoserver.org/download/    
也可以去github  https://github.com/geoserver/geoserver/pulls      
![1](https://user-images.githubusercontent.com/19277908/51523200-19365780-1e66-11e9-97b5-29e09a7a795e.png)    
一个版本有很多下载源：war,exe等            
推荐下载war版（压缩文件），解压即可用，免安装（部署到服务器时，直接拷贝，并安装tomcat服务即可）     
解压出来的文件，只要war文件即可      
![2](https://user-images.githubusercontent.com/19277908/51523202-19365780-1e66-11e9-9b1a-2d21d5a0e518.png)     

## 在tomcat上发布服务
必须是.war作为后缀名，如果是.zip，则手动修改      
![1](https://user-images.githubusercontent.com/19277908/51523333-6ca8a580-1e66-11e9-89df-f57973f836ce.png)    
可以指定一个配置文件，文件内容为：     
```
<Context reloadable="false"/>
```
deploy的实质：将压缩文件.war解压到webapps文件下     
![2](https://user-images.githubusercontent.com/19277908/51523335-6ca8a580-1e66-11e9-8dae-c0d48c95830f.png)      
![3](https://user-images.githubusercontent.com/19277908/51523336-6d413c00-1e66-11e9-99a4-353f93a21fe4.png)     

## 访问
访问：http://localhost:8080/geoserver2    
geoserver登录   
```
admin
geoserver
```

## GeoServer相关结构
作用：发布、管理数据    
1、数据   
2、服务    
![1](https://user-images.githubusercontent.com/19277908/51523461-aa0d3300-1e66-11e9-845b-a34b26f3ab8b.png)    
3、设置    
![2](https://user-images.githubusercontent.com/19277908/51523462-aa0d3300-1e66-11e9-86ee-cb25646ce92e.png)   
4、瓦片缓存    
![3](https://user-images.githubusercontent.com/19277908/51523464-aa0d3300-1e66-11e9-8f61-b25a38f2a99a.png)   
5、安全    
![4](https://user-images.githubusercontent.com/19277908/51523465-aaa5c980-1e66-11e9-98c6-58ecfad2c8a3.png)   
6、演示、工具    
![5](https://user-images.githubusercontent.com/19277908/51523466-aaa5c980-1e66-11e9-80a9-91f5457fca22.png)    

## 核心：数据
#### 1、工作区
管理工作区以下的图层等     
新建工作区    
![1](https://user-images.githubusercontent.com/19277908/51523589-01130800-1e67-11e9-9f89-65a12ac42ff9.png)    
URI填写公司官网之类的，随便   
#### 2、数据存储
真实的数据的存储   
添加    
![2](https://user-images.githubusercontent.com/19277908/51523590-01130800-1e67-11e9-9c9b-05b0ac1e02fd.png)   
![3](https://user-images.githubusercontent.com/19277908/51523592-01ab9e80-1e67-11e9-8809-86f5960893af.png)   
![4](https://user-images.githubusercontent.com/19277908/51523593-01ab9e80-1e67-11e9-9726-4a90be39e41e.png)   
字符集选择GBK或者GB2312，识别中文   
![5](https://user-images.githubusercontent.com/19277908/51523594-01ab9e80-1e67-11e9-9ca1-85e9bcbc4263.png)   
实际上是   
![6](https://user-images.githubusercontent.com/19277908/51523595-02443500-1e67-11e9-8fc4-56f2b21e4f60.png)   
是默认路径，可以修改   
将要添加的文件拷贝到该目录下，再在geoserver中添加即可   
![7](https://user-images.githubusercontent.com/19277908/51523596-02443500-1e67-11e9-92a7-b3696bdd1ba7.png)    
修改    
![8](https://user-images.githubusercontent.com/19277908/51523597-02dccb80-1e67-11e9-9f80-1fcc13542163.png)   
#### 3、图层
将存储的数据作为geoserver的服务图层发布（发布后仍可以修改设置）   
新建数据/在图层中，均可发布数据    
![1](https://user-images.githubusercontent.com/19277908/51523857-85fe2180-1e67-11e9-9f05-8a98bd7f4ac9.png)   
或者   
![2](https://user-images.githubusercontent.com/19277908/51523858-8696b800-1e67-11e9-9669-5bce1f1c11cd.png)    
发布   
数据选项卡    
![3](https://user-images.githubusercontent.com/19277908/51523859-8696b800-1e67-11e9-9e1a-394ed583404f.png)  
![4](https://user-images.githubusercontent.com/19277908/51523860-8696b800-1e67-11e9-8c0c-e1be2436ace0.png)  
![5](https://user-images.githubusercontent.com/19277908/51523862-872f4e80-1e67-11e9-97a3-7a85d179704c.png)   
发布选项卡   
WFS设置：防止崩溃   
![6](https://user-images.githubusercontent.com/19277908/51523863-872f4e80-1e67-11e9-8ca1-2530a0c2de78.png)   
WMS设置   
![7](https://user-images.githubusercontent.com/19277908/51523864-87c7e500-1e67-11e9-9c53-a7f9076df5e3.png)   
Opaque是不透明的   
瓦片生成设置Tile Caching    

#### 4、Styles
本质是描述性文件，可以手工写（一般用工具写好再导入），在发布图层时指定风格    
![1](https://user-images.githubusercontent.com/19277908/51523981-eee59980-1e67-11e9-9f6b-db55352dd2ce.png)   
添加   
![2](https://user-images.githubusercontent.com/19277908/51523983-eee59980-1e67-11e9-9c6f-06d44f518992.png)    
Style针对某一个文件，不具有通用的意义   
在ArcMap一类的软件中，风格化也是一个style文件   
#### 5、图层组
管理图层    
#### 6、Layer Preview
图层预览     
![3](https://user-images.githubusercontent.com/19277908/51523984-ef7e3000-1e67-11e9-92f7-621ea30690b5.png)    
