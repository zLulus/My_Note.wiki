翻译、总结自[How to debug binding in WPF](https://stackoverflow.com/questions/6823136/how-to-debug-binding-in-wpf)、[Debug Databinding Issues in WPF](http://www.wpftutorial.net/DebugDataBinding.html)、[How to debug WPF bindings](https://web.archive.org/web/20150820060128/http://www.zagstudio.com/blog/486#.VrNaZljUiUk)、[Debugging Data Bindings in a WPF or Silverlight Application](https://web.archive.org/web/20150624003901/http://blogs.msdn.com/b/wpfsldesigner/archive/2010/06/30/debugging-data-bindings-in-a-wpf-or-silverlight-application.aspx)、[WPF Snippet - Detecting Binding Errors](https://web.archive.org/web/20121102080959/http://www.switchonthecode.com/tutorials/wpf-snippet-detecting-binding-errors)   
官方调试内容包括[调试 WPF](https://docs.microsoft.com/zh-cn/visualstudio/debugger/debugging-wpf?view=vs-2019&WT.mc_id=DT-MVP-5003010)、[如何：显示 WPF 跟踪信息](https://docs.microsoft.com/zh-cn/visualstudio/debugger/how-to-display-wpf-trace-information?view=vs-2019&WT.mc_id=DT-MVP-5003010)    

Debug数据绑定的方式有以下几种:
DataBinding表达式无效， 使用`跟踪输出(Trace Output)`来解决。
DataBinding表达式有效，但结果不是预期的， 使用`调试转换器(Debug Converter)`来解决。

## 方法1：在输出窗口中跟踪消息
在示例中，TextBlock的Text属性绑定到StackPanel的属性`InvalidPath`，`InvalidPath`是一个不存在的属性。
```xml
<Window x:Class="DebugDataBinding.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" >
    <StackPanel x:Name="stack">
        <TextBlock Text="{Binding ElementName=stack, Path=InvalidPath}" />
    </StackPanel>
</Window>
```
在这种情况下，无效的数据绑定表达式由输出窗口中的跟踪消息报告：
```
System.Windows.Data Error: 39 : BindingExpression path error: 'InvalidPath' property not found on 'object' ''StackPanel' (Name='stack')'. BindingExpression:Path=InvalidPath; DataItem='StackPanel' (Name='stack'); target element is 'TextBlock' (Name=''); target property is 'Text' (type 'String')
```
注意：绑定到具有`NULL值`的属性的路径是`有效`的表达式，并且不会生成错误消息（例如，绑定到数据上下文的NULL的属性）。

#### 调整跟踪级别（.NET 3.5及更高版本）
NET3.5具有一项新功能，可让你将跟踪消息的详细信息级别设置为`无(None)`，`低(Low)`，`中(Medium)`或`高(High)`。
要设置跟踪级别，你必须在XAML中包括一个额外的名称空间：
```xml
<Window x:Class="DebugDataBinding.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:diag="clr-namespace:System.Diagnostics;assembly=WindowsBase">
 
    <StackPanel x:Name="stack">
        <TextBlock Text="{Binding ElementName=stack, Path=InvalidPath, 
                          diag:PresentationTraceSources.TraceLevel=High}" />
    </StackPanel>
</Window>
```
以下代码段显示了如何通过代码调整跟踪级别：
```C# 
PresentationTraceSources.DataBindingSource.Listeners.Add(new ConsoleTraceListener());
PresentationTraceSources.DataBindingSource.Switch.Level = SourceLevels.All;
```

## 方法2：使用ValueConverter进行调试
一个简单的技巧是编写一个值转换器(ValueConverter)，除了进入调试器外，它什么也不做。
```C#
/// <summary>
/// This converter does nothing except breaking the
/// debugger into the convert method
/// </summary>
public class DatabindingDebugConverter : IValueConverter
{
    public object Convert(object value, Type targetType, 
        object parameter, CultureInfo culture)
    {
        Debugger.Break();
        return value;
    }
 
    public object ConvertBack(object value, Type targetType, 
        object parameter, CultureInfo culture)
    {
        Debugger.Break();
        return value;
    }
}
```
```xml
<Window x:Class="DebugDataBinding.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:DebugDataBinding"
    Title="Window1" Height="300" Width="300">
 
    <Window.Resources>
        <local:DatabindingDebugConverter x:Key="debugConverter" />
    </Window.Resources>
 
    <StackPanel x:Name="stack">
        <TextBlock Text="{Binding ElementName=stack, Path=ActualWidth, 
                          Converter={StaticResource debugConverter}}" />
    </StackPanel>
</Window>
```
这样，在ValueConverter中就可以对TextBlock的`Text`进行调试了。
