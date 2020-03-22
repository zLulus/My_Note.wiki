MultiTrigger是在满足一组条件时应用属性值或执行操作的触发器     
在`MultiTrigger.Conditions`中填写`多个`触发条件，触发条件`同时满足`时，执行`MultiTrigger.Setters`中的内容   

举个栗子：    
```C#
<Style TargetType="CheckBox" >
	<Style.Triggers>
		<MultiTrigger >
			<MultiTrigger.Conditions>
				<Condition Property="IsChecked"
						   Value="true" />
				<Condition Property="Content" 
						   Value="飞鸟相与还。"/>
			</MultiTrigger.Conditions>

			<MultiTrigger.Setters>
				<Setter Property="FontSize" Value="20" />
				<Setter Property="Foreground" Value="Blue" />
			</MultiTrigger.Setters>
		</MultiTrigger>
	</Style.Triggers>
</Style>
```
```C#
<StackPanel Grid.Row="1">
	<CheckBox Content="山气日夕佳，"/>
	<CheckBox Content="飞鸟相与还。"/>
	<CheckBox Content="此中有真意，"/>
	<CheckBox Content="欲辨已忘言。"/>
</StackPanel>
```

实现效果    
![20200322_204159](https://user-images.githubusercontent.com/19277908/77249665-a7f55e80-6c3a-11ea-8a50-9fe7231ad2d9.gif)    

#### 示例代码
[MultiTriggerDemo](https://github.com/zLulus/NotePractice/blob/dev3/WPF/WpfDemo/Trigger/MultiTriggerDemo.xaml)   

#### 参考资料
[MultiTrigger 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.multitrigger?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)    