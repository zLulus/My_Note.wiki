效果如图：     
![20200318_124303](https://user-images.githubusercontent.com/19277908/76926034-3e402200-68d3-11ea-869d-d01f83f3ad57.gif)     

重点是判断滑动到DataGrid底端（VerticalOffset等于ScrollableHeight），则继续加载数据     
```C#
private void DataGrid_ScrollChanged(object sender, ScrollChangedEventArgs e)
{
	var scrollViewer = e.OriginalSource as ScrollViewer;
	if (e.VerticalOffset!=0 && e.VerticalOffset == scrollViewer.ScrollableHeight)
	{
		GenerateData();
	}
}
```

#### 示例代码
[LoadingDataAsync](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/LoadingDataAsync)   

#### 参考资料
[WPF ScrollViewer panning](https://stackoverflow.com/questions/6221758/wpf-scrollviewer-panning)    