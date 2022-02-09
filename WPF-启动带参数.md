两个项目`WpfStartupWithArgsDemo`（WPF项目）和`WpfStartupWithArgsDemo.Console`（控制台项目）    
启动控制台项目`WpfStartupWithArgsDemo.Console`，在代码中启动`WpfStartupWithArgsDemo`，并传递参数     
```C#
string exePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "..\\..\\..\\WpfStartupWithArgsDemo\\bin\\Debug\\WpfStartupWithArgsDemo.exe");
if (File.Exists(exePath))
{
    ProcessStartInfo startInfo = new ProcessStartInfo(exePath, string.Format("{0} {1} {2}", "FirstArg", exePath, 3))
    {
        CreateNoWindow = true,
        UseShellExecute = false
    };

    Process.Start(startInfo);

    Environment.Exit(0);
}
```
在`WpfStartupWithArgsDemo`的`Startup`事件中接收参数    
```xml
<Application x:Class="WpfStartupWithArgsDemo.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:WpfStartupWithArgsDemo"
             Startup="App_OnStartup">
</Application>
```
```C#
private void App_OnStartup(object sender, StartupEventArgs e)
{
    ObservableCollection<string> data = new ObservableCollection<string>();
    for (int i = 0; i < e.Args.Length; i++)
    {
        data.Add(e.Args[i]);
        Console.WriteLine(e.Args[i]);
    }
}
```

#### 示例代码
[WpfStartupWithArgsDemo](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfStartupWithArgsDemo)

#### 参考资料
[How to start WPF based on Arguments](https://stackoverflow.com/questions/11769113/how-to-start-wpf-based-on-arguments)