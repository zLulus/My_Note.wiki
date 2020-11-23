这是在做弹幕的时候遇到的一个需求  透明背景，拖动弹幕    
![942899-20201120114414659-727127879](https://user-images.githubusercontent.com/19277908/99924042-9b9a4600-2d73-11eb-87ee-b8ba22e5de1d.gif)    

```C#
private void Window_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    base.OnMouseLeftButtonDown(e);

    // Begin dragging the window
    this.DragMove();
}
```

#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/NoneBorder   
