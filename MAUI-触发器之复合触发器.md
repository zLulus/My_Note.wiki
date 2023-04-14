MAUI的MultiTrigger是一种属性触发器，它允许您设置多个条件以触发属性的更改。与单一属性触发器（如Trigger和DataTrigger）不同，MultiTrigger允许您在多个属性满足特定条件时设置属性的值。

MultiTrigger的语法与Trigger类似，只是添加了更多的条件。在XAML中，您可以使用<MultiTrigger>元素来定义MultiTrigger，并使用<Setter>元素来设置属性的值。例如，您可以使用MultiTrigger来更改控件的前景色和背景色，只有在多个属性都满足特定条件时才会发生。

MultiTrigger的一个常见用途是根据多个控件属性的值来自定义控件的样式。例如，您可以创建一个MultiTrigger，当鼠标悬停在按钮上时，将按钮的前景色和背景色设置为不同的值。这样，当鼠标悬停在按钮上时，按钮的外观将更改。

总之，MultiTrigger是一个强大的工具，可以帮助您根据多个属性的值来自定义控件的样式和行为。

这里有一个示例：
```xml
<VerticalStackLayout>
    <Label Text="Enter 'Hello', the input box will turn pink"></Label>
    <Entry x:Name="entry">
        <Entry.Triggers>
            <MultiTrigger TargetType="Entry">
                <MultiTrigger.Conditions>
                    <BindingCondition Binding="{Binding Source={x:Reference entry},Path=Text.Length}" Value="5" />
                    <PropertyCondition Property="Text" Value="Hello" />
                </MultiTrigger.Conditions>
                <Setter Property="BackgroundColor" Value="Pink" />
            </MultiTrigger>
        </Entry.Triggers>
    </Entry>
</VerticalStackLayout>
```
在输入框中，定义了一个 MultiTrigger 触发器，它包含了两个触发条件：当输入框中的文本长度等于 5 且文本内容等于 "Hello" 时，就会执行 Setter 设置器将输入框的背景色改变成粉色（Pink）。
效果如图：
![复合触发器](https://user-images.githubusercontent.com/19277908/231964113-4e12a99b-2f76-4e01-a8c9-c7f6290b4d62.gif)
MultiTrigger 是 MAUI 中的一个复合触发器，它可以同时满足多个条件时触发设置。在这个例子中，只有同时满足文本长度等于 5 和文本内容等于 "Hello" 时，才会执行 Setter 设置器改变输入框的背景色。这种情况下，MultiTrigger 可以简化代码的编写和管理，避免出现多个单一条件触发器的组合，从而提高代码的可读性和可维护性。

#### 示例代码
[MultiTriggersWithEntryPage.xaml](https://github.com/zLulus/NotePractice/blob/develop/MAUI/Maui.Demo/Maui.Demo/Pages/Triggers/MultiTriggersWithEntryPage.xaml)

#### 参考资料
[多触发器](https://learn.microsoft.com/zh-cn/dotnet/maui/fundamentals/triggers?view=net-maui-7.0&WT.mc_id=DT-MVP-5003010#multi-triggers)