MouseDown是`冒泡`事件，因此仅当不会在子级别处理它时才会触发   
要捕获相同的内容，您需要使用PreviewMouseDown事件，它是一个`隧道`事件    

或者通过`AddHandler`设置事件   
```C#
InitializeComponent(); 
AddHandler(FrameworkElement.MouseDownEvent, new MouseButtonEventHandler(Button_MouseDown), true);
```

#### 参考资料
[MouseDown event not working WPF](https://social.msdn.microsoft.com/Forums/en-US/61807025-d4c4-41e0-b648-b11183065009/mousedown-event-not-working-wpf)