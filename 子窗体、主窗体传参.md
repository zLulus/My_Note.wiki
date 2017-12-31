## 在主窗体里面操纵子窗体的控件
子窗体
```C#
<Label x:Name="DialogLabel"></Label>
```  
主窗体
```C#
<Grid>
	<Grid.RowDefinitions>
		<RowDefinition Height="*"></RowDefinition>
		<RowDefinition Height="*"></RowDefinition>
	</Grid.RowDefinitions>
	<TextBox Margin="20" x:Name="InputTextBox"></TextBox>
	<Button Margin="20" Grid.Row="1" Content="打开弹窗" Click="OpenDialog"></Button>
</Grid>
```  
主窗体点击事件操作
```C#
private void OpenDialog(object sender, RoutedEventArgs e)
{
	Dialog dialog = new Dialog();
        //在主窗体里面操纵子窗体的控件
	dialog.DialogLabel.Content = InputTextBox.Text;
	dialog.ShowDialog();
}
```  
直接在主窗体里面操纵子窗体的控件，进行一系列操作，业务逻辑也放在主窗体   

## ShowDialog,DialogResult的判断可以这样解决：
前台对应控件Text绑定Name  
![3](https://user-images.githubusercontent.com/19277908/33653857-4a01574a-daa9-11e7-8381-0811ab374427.png)   
判断控件Text   
![4](https://user-images.githubusercontent.com/19277908/33653858-4a41efe4-daa9-11e7-884c-13c6692dc08d.png)   