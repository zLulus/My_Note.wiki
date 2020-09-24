效果如图所示

解决方法是设置`Owner`属性
关键代码
```C#
//GetForegroundWindow API
[DllImport("user32.dll")]
static extern IntPtr GetForegroundWindow();

//从Handle中获取Window对象
static Window GetWindowFromHwnd(IntPtr hwnd)
{
    var window = HwndSource.FromHwnd((IntPtr)hwnd);
    dynamic customWindow = window.RootVisual;
    return customWindow;
}

//调用GetForegroundWindow然后调用GetWindowFromHwnd
static Window GetTopWindow()
{
    var hwnd = GetForegroundWindow();
    if (hwnd == null)
        return null;

    return GetWindowFromHwnd(hwnd);
}

public NotShowInTaskbarWindow(bool isSetOwner,Window window=null)
{
    InitializeComponent();
    if (isSetOwner)
    {
        if (window != null)
        {
            Owner = window;
        }
        else
        {
            Owner = GetTopWindow();
            //如果有传参UserControl作为内容，可以尝试使用Window.GetWindow(DependencyObject) 方法
        }
    }
}
```

#### 示例代码
[]()

#### 参考资料
[WPF中Window的ShowInTaskbar、Owner和Topmost属性](https://github.com/zLulus/My_Note/wiki/WPF%E4%B8%ADWindow%E7%9A%84ShowInTaskbar%E3%80%81Owner%E5%92%8CTopmost%E5%B1%9E%E6%80%A7)
[Get WPF window by hWnd](https://stackoverflow.com/questions/5822026/get-wpf-window-by-hwnd)
[Window.GetWindow(DependencyObject) 方法](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.window.getwindow?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)