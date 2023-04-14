MAUI的属性触发器允许用户在属性的值更改时自动执行操作。它们的主要目的是帮助用户创建响应性更强的用户界面，例如：  
动态更改控件的属性：当某个属性的值发生变化时，可以自动更改控件的另一个属性。例如，当用户在文本框中输入文本时，可以自动启用或禁用按钮。   
触发复杂的操作：当某个属性的值更改时，可以触发复杂的操作，例如发送电子邮件或在后台更新数据。   
实现可观察对象：当您想要监视对象的属性并在属性值更改时做出响应时，属性触发器是非常有用的。例如，当某个对象的状态更改时，可以自动将状态信息显示在屏幕上。    
总的来说，MAUI的属性触发器是一种非常有用的工具，可以使应用程序更加生动。它们允许用户在属性值更改时自动执行操作，从而减少了编写冗余代码的需要，并提高了代码的可读性和可维护性。    

下面是一个基于属性触发器的示例：    
```xml
<Switch x:Name="MySwitch"/>
<Entry x:Name="MyEntry" IsEnabled="{Binding IsToggled, Source={x:Reference MySwitch}}">
    <Entry.Triggers>
        <Trigger TargetType="Entry" Property="IsEnabled" Value="True">
            <Setter Property="Placeholder" Value="Enter some text"/>
        </Trigger>
        <Trigger TargetType="Entry" Property="IsEnabled" Value="False">
            <Setter Property="Placeholder" Value="Text entry is disabled"/>
        </Trigger>
    </Entry.Triggers>
</Entry>
```
效果如图：    
![2023-04-14-12-24-14](https://user-images.githubusercontent.com/19277908/231941661-73983f90-5010-42d5-8c8b-bd3625f4b6db.gif)    
在这个例子中，我们将一个Entry控件的IsEnabled属性绑定到一个Switch控件的IsToggled属性，这样当Switch控件的状态改变时，Entry控件的IsEnabled属性也会随之改变。   
我们定义了两个属性触发器，用于监视Entry控件的IsEnabled属性的值，并相应地修改Placeholder属性的值。当IsEnabled属性的值为True时，将Placeholder属性设置为"Enter some text"，否则将其设置为"Text entry is disabled"。    
通过这种方式，我们可以轻松地实现动态的用户界面，使得界面元素可以根据其他元素的状态自动变化。同时，我们还可以使用绑定来进一步简化代码，并减少手动处理控件属性的需要。 

这个例子我们也可以换一个写法：
```xml
<ContentPage.Resources>
    <ResourceDictionary>
        <Style TargetType="Entry" x:Name="MyEntryStyle">
            <Setter Property="IsEnabled" Value="{Binding IsToggled, Source={x:Reference MySwitch}}"/>
            <Setter Property="Placeholder" Value="Enter some text"/>
            <Style.Triggers>
                <Trigger TargetType="Entry" Property="IsEnabled" Value="False">
                    <Setter Property="Placeholder" Value="Text entry is disabled"/>
                </Trigger>
                <Trigger TargetType="Entry" Property="IsEnabled" Value="True">
                    <Setter Property="Placeholder" Value="Enter some text"/>
                </Trigger>
            </Style.Triggers>
        </Style>
    </ResourceDictionary>
</ContentPage.Resources>
<StackLayout>
    <Switch x:Name="MySwitch" IsToggled="True"/>
    <Entry x:Name="MyEntry" Style="{StaticResource MyEntryStyle}"/>
</StackLayout>
```

#### 示例代码 
[PropertyTriggerPage.xaml](https://github.com/zLulus/NotePractice/blob/develop/MAUI/Maui.Demo/Maui.Demo/Pages/Triggers/PropertyTriggerPage.xaml)   
[PropertyTriggerPageWithStylePage.xaml](https://github.com/zLulus/NotePractice/blob/develop/MAUI/Maui.Demo/Maui.Demo/Pages/Triggers/PropertyTriggerPageWithStylePage.xaml)

#### 参考资料
[属性触发器](https://learn.microsoft.com/zh-cn/dotnet/maui/fundamentals/triggers?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010#property-triggers) 