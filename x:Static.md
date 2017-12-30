用途：访问代码中的变量等   

后台定义一个变量
```C#
public partial class GetStaticFromBackgroundCode : Window
{
	public static string Name = "这是来自后台的静态变量";
	public GetStaticFromBackgroundCode()
	{
		InitializeComponent();
	}
}
```
前端访问
```C#
<TextBox Text="{x:Static local:GetStaticFromBackgroundCode.Name}"></TextBox>
```

#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/GetStaticFromBackgroundCode