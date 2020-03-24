## GIS数据源
地图数据   
影像数据  
数字化测绘数据  
实验观测数据   
社会经济数据   
各种文字报告和立法文件    
#### 参考资料
[GIS数据来源](https://www.jianshu.com/p/6cee8c11f014)  
[GIS数据源](https://malagis.com/gis-data-sources.html)    

## GIS数据格式
每个软件（ArcGIS、SuperMap、MapGIS等等）也都喜欢自己整一套数据格式，更想让自己开发的数据结构成为标准，这些厂商为了达到商业目的各自为阵，给我们这些学习和使用者带来了很多麻烦，增加了学习成本，数据互操作困难，这个软件编辑的数据，那个软件打不开     

有意思的是这种格式间的壁垒，却让有心之人嗅到了商机，从而很多格式转换工具被开发出来，比如著名的 `FME(Feature Manipulate Engine)`，支持`100多种不同 GIS 空间数据格式之间的转换`     

![v2-8d67300dcc36b8a1c3f6a711037b5fc6_720w](https://user-images.githubusercontent.com/19277908/77379873-b2664400-6d71-11ea-80df-b3826b159532.jpg)    

#### 本质
透过现象看本质，`数据模型决定数据结构，数据格式又是根据数据结构设计的。`   
就矢量数据模型来说，需要描述的无非是`几何实体（点、线、面）、空间关系、空间索引、空间参考、一般属性等内容`，所以无论是什么数据格式的文件，基本都是在和上面这些信息打交道，有的格式可能注重于读写效率、有的可能没有保存拓扑关系、有的可能注重数据压缩。    
栅格数据是将空间分割成有规律的`网格`，每一个网格称为一个`单元（像素）`，并在各单元上赋予相应的属性值来表示实体的一种数据形式，它的数据结构较于矢量数据更加简单了。各种数据格式的差异主要体现在压缩方式、读写效率、元数据等方面。    

#### 文件型数据源
![QQ图片20200324092748](https://user-images.githubusercontent.com/19277908/77379292-40412f80-6d70-11ea-903a-f6f8fad4141a.png)    
![QQ图片20200324092821](https://user-images.githubusercontent.com/19277908/77379295-420af300-6d70-11ea-9a3b-1b6d9bbbf20e.png)   
#### 数据库型数据源
Oracle   
Sql Server  
Mysql   
Sqlite  
Postgresql  
PostGIS   
MongoDB   
......   
#### Web型数据源
OGC   
iServerREST   
SuperMapCloud  
MapWorld   
ChinaRS  
GoogleMaps  
OpenStreetMap  
......    
#### 参考资料
[从零开始GIS（Ⅱ）— 五花八门的数据格式](https://zhuanlan.zhihu.com/p/63376434)   
[GISer必备数据格式清单](https://zhuanlan.zhihu.com/p/26786188)    
