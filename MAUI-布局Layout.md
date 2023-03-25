MAUI框架提供了多种布局(layout)选项，可以让大家轻松地定位和排列界面元素。   
<img width="366" alt="2" src="https://user-images.githubusercontent.com/19277908/227690143-60f5e336-629d-4071-8824-a18266d90279.png">    
以下是一些常见的MAUI布局：    
`StackLayout`：可以将子元素堆叠在一起，可以垂直或水平堆叠。[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。    
`HorizontalStackLayout`：在一维水平堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010)性能高。[HorizontalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.horizontalstacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。   
`VerticalStackLayout`：在一维垂直堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout)性能高。 [VerticalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.verticalstacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。   
`Grid`：基于行和列的网格布局，允许你按照网格的行列方式放置元素。  
`AbsoluteLayout`：可以根据 X 和 Y 坐标放置元素，使其相对于其父元素的左上角位置对齐。   
`FlexLayout`：基于弹性盒模型的布局，可以使用弹性和对齐方式来控制子元素的定位和尺寸。   
`BindableLayout`：可绑定布局使派生自 [Layout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.layout?WT.mc_id=DT-MVP-5003010) 类的任何布局类都可以通过绑定到项集合来生成其内容，并可以选择使用 DataTemplate设置每个项的外观。   
这些布局都有自己的特点和用途，你可以根据你的需求选择适合的布局。   

下面是每个布局的详细说明：    
[MAUI 布局Layout StackLayout](https://github.com/zLulus/My_Note/wiki/MAUI-%E5%B8%83%E5%B1%80Layout-StackLayout)      
[MAUI 布局Layout Grid](https://github.com/zLulus/My_Note/wiki/MAUI-%E5%B8%83%E5%B1%80Layout-Grid)   
[MAUI 布局Layout AbsoluteLayout](https://github.com/zLulus/My_Note/wiki/MAUI-%E5%B8%83%E5%B1%80Layout-AbsoluteLayout)   
[MAUI 布局Layout FlexLayout](https://github.com/zLulus/My_Note/wiki/MAUI-%E5%B8%83%E5%B1%80Layout-FlexLayout)   
[MAUI 布局Layout BindableLayout](https://github.com/zLulus/My_Note/wiki/MAUI-%E5%B8%83%E5%B1%80Layout-BindableLayout)

#### 参考资料
[布局](https://learn.microsoft.com/zh-cn/dotnet/maui/user-interface/layouts/?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010)
