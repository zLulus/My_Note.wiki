效果：     
![20200417_100025](https://user-images.githubusercontent.com/19277908/79524178-68336280-8092-11ea-8d84-8c28698937ae.gif)    

主窗体打开弹窗ModifyTextDialog   
```C#
private void ModifyTextClick(object sender, RoutedEventArgs e)
{
	ModifyTextDialog dialog = new ModifyTextDialog(myTextBlock.Text);
	var r= dialog.ShowDialog();
        //得到弹窗返回结果，如果是true
	if (r.HasValue && r.Value==true)
	{
		myTextBlock.Text = dialog.myTextBox.Text;
	}
}
```

窗体事件：
```C#
private void OkClick(object sender, RoutedEventArgs e)
{
	//设置结果
	this.DialogResult = true;
	this.Close();
}

private void CancleClick(object sender, RoutedEventArgs e)
{
	this.DialogResult = false;
	this.Close();
}
```

#### 示例代码
[MoveAndResizeControl](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/MoveAndResizeControl) 的`move and rezise TextBlock`文本框，右键“修改文字内容”    