## Trigger分类
Trigger   
MultiTrigger   
DataTrigger   
MultiDataTrigger   
EventTrigger   

## EventTrigger
```C#
<CheckBox Content="随着鼠标划入划出，长度改变" HorizontalAlignment="Left" Width="70">
	<CheckBox.Resources>
		<Style TargetType="{x:Type CheckBox}">
			<Setter Property="Foreground" Value="OrangeRed"></Setter>
			<Style.Triggers>
				<!--当鼠标划入，增加长度-->
				<EventTrigger RoutedEvent="MouseEnter">
					<EventTrigger.Actions>
						<BeginStoryboard>
							<Storyboard>
								<!--这里设置了一个动画，持续时间是0.2秒，改变属性为Width，目标数值是200-->
								<DoubleAnimation Duration="0:0:0.2" 
												 Storyboard.TargetProperty="Width" 
												 To="200"></DoubleAnimation>
							</Storyboard>
						</BeginStoryboard>
					</EventTrigger.Actions>
				</EventTrigger>
				<!--当鼠标划出，减小长度-->
				<EventTrigger RoutedEvent="MouseLeave">
					<EventTrigger.Actions>
						<BeginStoryboard>
							<Storyboard>
								<DoubleAnimation Duration="0:0:0.2" 
												 Storyboard.TargetProperty="Width" 
												 To="70"></DoubleAnimation>
							</Storyboard>
						</BeginStoryboard>
					</EventTrigger.Actions>
				</EventTrigger>
			</Style.Triggers>
		</Style>
	</CheckBox.Resources>
</CheckBox>
```

## Trigger
![2](https://user-images.githubusercontent.com/19277908/33599815-40477a62-d9e2-11e7-82ee-66d7a45fd9e1.png)  

## 举例
![1](https://user-images.githubusercontent.com/19277908/33598921-674d5d64-d9df-11e7-9c3d-3fa834c3f84b.png)  