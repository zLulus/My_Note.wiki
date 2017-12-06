## Bug1
decimal数据类型不报错，但是无法绘制     

## Bug2
vm赋给v之前，livechart控件绑定的数据源需要实例化，否则之后实例化赋值一系列无效（无法反映在界面上）   
#### View
![1](https://user-images.githubusercontent.com/19277908/33651524-1cb09e02-daa1-11e7-904f-9d0d664e19b2.png)
#### 后台上下文赋数据源
![2](https://user-images.githubusercontent.com/19277908/33651525-1cf4f5e8-daa1-11e7-9102-da0812e7c8da.png)
#### VM构造函数
![3](https://user-images.githubusercontent.com/19277908/33651526-1d3691ec-daa1-11e7-8da2-f633ac1b8ce1.png)
#### 错误
![4](https://user-images.githubusercontent.com/19277908/33651527-1d7a29e8-daa1-11e7-8aa0-97fa21dd9e91.png)
