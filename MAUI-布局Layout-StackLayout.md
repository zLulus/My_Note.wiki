`StackLayout`：可以将子元素堆叠在一起，可以垂直或水平堆叠。
`HorizontalStackLayout`：在一维水平堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010)性能高。
`VerticalStackLayout`：在一维垂直堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout)性能高。 

默认情况下，[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010) 是垂直方向。   
下面的例子将[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010)、[HorizontalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.horizontalstacklayout?WT.mc_id=DT-MVP-5003010)、[VerticalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.verticalstacklayout?WT.mc_id=DT-MVP-5003010)合在一起使用，可以看出，它们可以用作包含其他子布局的父布局。
```xml
<!--Orientation=Vertical-->
<StackLayout>
    <VerticalStackLayout>
        <Label Text="StackLayout Demo" Style="{StaticResource TitleLabel}"></Label>
        <Label Text="First Label"></Label>
        <Entry Placeholder="Enter something"></Entry>
        <HorizontalStackLayout>
            <Label Text="Second Label"></Label>
            <Entry Placeholder="Enter something"></Entry>
            <Label Text="Third Label"></Label>
            <Entry Placeholder="Enter something"></Entry>
            <VerticalStackLayout>
                <Label Text="4th Label" Background="Pink"></Label>
                <Label Text="5th Label" Background="#FFA07A"></Label>
            </VerticalStackLayout>
        </HorizontalStackLayout>
        <Label Text="6th Label"></Label>
        <Entry Placeholder="Enter something"></Entry>
    </VerticalStackLayout>
    <HorizontalStackLayout>
        <Label Text="7th Label"></Label>
        <Label Text="8th Label" Margin="10,0,0,0"></Label>
    </HorizontalStackLayout>
</StackLayout>
```
效果如图    
![1](https://user-images.githubusercontent.com/19277908/227690127-140cf6b4-0c2d-45dd-9828-265f301ec611.png)    

#### 示例代码
[StackLayoutPage](https://github.com/zLulus/NotePractice/blob/dev3/MAUI/Maui.Demo/Maui.Demo/Pages/Layouts/StackLayoutPage.xaml)

#### 参考资料
[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/maui/user-interface/layouts/stacklayout?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010)   
[HorizontalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/maui/user-interface/layouts/horizontalstacklayout?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010)   
[VerticalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/maui/user-interface/layouts/verticalstacklayout?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010)   