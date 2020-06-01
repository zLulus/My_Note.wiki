#### 效果    
![TIM图片20200601163559](https://user-images.githubusercontent.com/19277908/83391721-76f98d00-a426-11ea-9fbe-db1560aef1b5.png)

#### 实现代码  
```xml
<Grid>
    <ProgressBar Value="50" Name="pbStatus"/>
    <TextBlock HorizontalAlignment="Center" VerticalAlignment="Center" Text="{Binding ElementName=pbStatus, Path=Value, StringFormat={}{0:0}%}"></TextBlock>
</Grid>
```

#### 示例代码
[ProcessBarWithTextWindow](https://github.com/zLulus/NotePractice/blob/dev3/WPF/WpfDemo/ProcessBars/ProcessBarWithTextWindow.xaml)

#### 参考资料
[Text on a ProgressBar in WPF](https://stackoverflow.com/questions/75924/text-on-a-progressbar-in-wpf)