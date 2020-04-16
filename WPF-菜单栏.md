```C#
<Border >
	<!--菜单栏-->
	<Border.ContextMenu>
		<ContextMenu>
			<MenuItem Header="修改文字内容" Click="ModifyTextClick"></MenuItem>
			<MenuItem Header="删除" Click="DeleteClick"></MenuItem>
		</ContextMenu>
	</Border.ContextMenu>
</Border>
```

也可以在后端动态生成    
```C#
//添加菜单栏
var menu = new MenuItem();
menu.Header = "menu1";
menu.Click += (s, e) =>
{
	//do something
};
//menu.IsEnabled = true;
myBorder2.ContextMenu = new ContextMenu();
myBorder2.ContextMenu.Items.Add(menu);
```

#### 参考资料
[ContextMenus](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ContextMenus)