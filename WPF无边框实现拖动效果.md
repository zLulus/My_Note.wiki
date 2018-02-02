```C#
private void hahaWindow_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    base.OnMouseLeftButtonDown(e);

    // Begin dragging the window
    this.DragMove();
}
```