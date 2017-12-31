#### 就近原则
1、“行内”覆盖“嵌入”，“嵌入”覆盖“外部”   
Style.xml   
```C#
<Window.Resources>   
    <Grid.Resources>   
….中间层
        <Button.Resources>   
        </Button.Resources>  
    </Grid.Resources> 
</Window.Resources>     
```
#### 举例
下例中，Button显示Coral的颜色，如果去掉Coral，则显示Chartreuse，去掉行内和嵌入，才显示Aqua    
Coral>Chartreuse>Aqua    
```C#
<Grid>
	<Grid.Resources>
		<!--外部-->
		<Style TargetType="Button">
			<Setter Property="Background" Value="Aqua"></Setter>
		</Style>
	</Grid.Resources>
	<!--行内-->
	<Button Background="Coral">
		<Button.Resources>
			<!--嵌入-->
			<Style TargetType="Button">
				<Setter Property="Background" Value="Chartreuse"></Setter>
			</Style>
		</Button.Resources>
	</Button>
</Grid>
```
给外部资源命名，并在行内引用，则此时外部->行内    
Coral>Aqua>Chartreuse    
```C#
<Grid>
	<Grid.Resources>
		<!--外部以行内的形式存在-->
		<Style TargetType="Button" x:Key="ButtonStyle">
			<Setter Property="Background" Value="Aqua"></Setter>
		</Style>
	</Grid.Resources>
	<!--行内-->
	<Button Background="Coral" Style="{StaticResource ButtonStyle}">
		<Button.Resources>
			<!--嵌入-->
			<Style TargetType="Button">
				<Setter Property="Background" Value="Chartreuse"></Setter>
			</Style>
		</Button.Resources>
	</Button>
</Grid>
```
2、同级别遵循“就近”    

#### 不能共存
![1](https://user-images.githubusercontent.com/19277908/33599142-2f356bdc-d9e0-11e7-9f9b-f072b18aa9ae.png)   
   