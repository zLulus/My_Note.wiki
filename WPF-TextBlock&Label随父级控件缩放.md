效果：    
![20200416_200544](https://user-images.githubusercontent.com/19277908/79454471-dee24880-801d-11ea-9146-d585660cbd7d.gif)     

需要Label/textblock的文字大小随resize改变，则使用Viewbox
```C#
<Viewbox Stretch="Uniform">
	<TextBlock Name="myTextBlock" Text="move and rezise TextBlock"></TextBlock>
</Viewbox>
```

#### 参考资料
[How to set textblock or label with resizable font size in WPF?](https://stackoverflow.com/questions/1464185/how-to-set-textblock-or-label-with-resizable-font-size-in-wpf)