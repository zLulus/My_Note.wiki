官方有2D的资料[Spatial relationships](https://developers.arcgis.com/net/latest/wpf/sample-code/spatial-relationships/)，本文完成三维的立方体是否相交的判定，效果如图    
[立方体](https://user-images.githubusercontent.com/19277908/98502752-bfe32680-228d-11eb-9a57-b62519691e1e.gif)      

#### 实现思路
一、地图初始化
使用`SceneView`初始化地图
创建三个图层，原始建筑数据的`基础图层`，绘制立方体的`绘制图层`，和显示相交结果的`结果图层`（这里均使用了shp文件作为基础创建图层）   
设置图层的`Renderer`属性，将`Z`属性作为高程显示出来    
二、绘制立方体
通过交互获得点坐标   
弹窗设置立方体的高程   
注意，这里可以绘制多于六面的立方体，只是示例使用了六面立方体     
根据点集合和高程数据，在绘制图层创建立方体   
三、计算二者关系
根据点击位置，查询在指定范围内目标图层是否有数据，如果有，则选中   
选择了`基础图层`和`绘制图层`的数据后，经过数据处理（创建有正确高程的Polygon对象），调用`GeometryEngine`中的`Intersects`和`Intersections`方法查询二者是否有相交，以及相交的结果    

#### 示例代码
[CubeCollision.xaml](https://github.com/zLulus/NotePractice/blob/dev3/WPF/ArcGISWpfDemo/ArcGIS3D.WpfDemo/CubeCollision.xaml)   
[CubeCollision.xaml.cs](https://github.com/zLulus/NotePractice/blob/dev3/WPF/ArcGISWpfDemo/ArcGIS3D.WpfDemo/CubeCollision.xaml.cs)    