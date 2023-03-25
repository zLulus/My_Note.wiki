MAUI框架提供了多种布局(layout)选项，可以让大家轻松地定位和排列界面元素。
以下是一些常见的MAUI布局：
`StackLayout`：可以将子元素堆叠在一起，可以垂直或水平堆叠。[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。
`HorizontalStackLayout`：在一维水平堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout?WT.mc_id=DT-MVP-5003010)性能高。[HorizontalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.horizontalstacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。
`VerticalStackLayout`：在一维垂直堆栈中组织子视图，比[StackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.stacklayout)性能高。 [VerticalStackLayout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.verticalstacklayout?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。
`Grid`：基于行和列的网格布局，允许你按照网格的行列方式放置元素。
`AbsoluteLayout`：可以根据 X 和 Y 坐标放置元素，使其相对于其父元素的左上角位置对齐。
`FlexLayout`：基于弹性盒模型的布局，可以使用弹性和对齐方式来控制子元素的定位和尺寸。
`BindableLayout`：可绑定布局使派生自 [Layout](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.layout?WT.mc_id=DT-MVP-5003010) 类的任何布局类都可以通过绑定到项集合来生成其内容，并可以选择使用 DataTemplate设置每个项的外观。
这些布局都有自己的特点和用途，你可以根据你的需求选择适合的布局。

## StackLayout & HorizontalStackLayout & VerticalStackLayout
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
#### 示例代码
[StackLayoutPage](https://github.com/zLulus/NotePractice/blob/dev3/MAUI/Maui.Demo/Maui.Demo/Pages/Layouts/StackLayoutPage.xaml)

## Grid

## AbsoluteLayout

## FlexLayout

## BindableLayout


