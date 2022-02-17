引用`Microsoft.Toolkit.Uwp.UI.Controls`，使用`DropShadowPanel`    
```xml
<controls:DropShadowPanel Color="Black"
                            OffsetX="10"
                            OffsetY="10"
                            BlurRadius="50"
                            ShadowOpacity=".7"
                            Width="220"
                            Height="120"
                            HorizontalContentAlignment="Stretch"
                            VerticalContentAlignment="Stretch">
    <Border CornerRadius="45" Background="#F6F6F6">
        <TextBlock Text="Create Shadow(实现阴影)" HorizontalAlignment="Center" VerticalAlignment="Center"></TextBlock>
    </Border>
</controls:DropShadowPanel>
```

#### 示例代码
[CreateShadowDemo.xaml](https://github.com/zLulus/NotePractice/blob/dev3/UWP/UWPDemo/UWPDemo/UserControls/CreateShadowDemo.xaml)

#### 参考资料
[DropShadowPanel](https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/dropshadowpanel?WT.mc_id=DT-MVP-5003010)
[UWP: Create shadow in XAML [duplicate]](https://stackoverflow.com/questions/46052953/uwp-create-shadow-in-xaml)