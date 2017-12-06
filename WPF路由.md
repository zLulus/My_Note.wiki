## 举例：窗口-用户控件-布局控件-…-按钮
按钮的点击事件：先由按钮的Click相应，然后….，然后布局控件，然后用户控件，然后窗口   
类似异常，直到“处理完成”   
（实际上一般按钮自己处理即可）   

## 路由事件
![1](https://user-images.githubusercontent.com/19277908/33646655-ac259724-da8b-11e7-8f64-b3ebe55b080e.png)

## 路由优先级：local>trigger>setter
![2](https://user-images.githubusercontent.com/19277908/33646656-ac6327d8-da8b-11e7-857b-a37d83124a88.png)
在local中设置了宽度，trigger的修改则无效了    