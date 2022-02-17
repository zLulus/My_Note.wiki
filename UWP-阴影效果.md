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
效果   
![QQ图片20220217114106](https://user-images.githubusercontent.com/19277908/154400872-6d9007b7-cb90-4d55-b1d1-55b414fe6e6a.png)   

说明     
BlurRadius（double）：获取或设置投影的模糊半径  
Color（Color）：获取或设置投影的颜色   
IsSupported（bool）：获取平台是否支持投影的值  
OffsetX（double）：获取或设置投影的 x 偏移量  
OffsetY（double）：获取或设置投影的 y 偏移量   
OffsetZ（double）：获取或设置投影的 z 偏移量  
ShadowOpacity（double）：获取或设置投影的不透明度    

#### 示例代码
[CreateShadowDemo.xaml](https://github.com/zLulus/NotePractice/blob/dev3/UWP/UWPDemo/UWPDemo/UserControls/CreateShadowDemo.xaml)

#### 参考资料
[DropShadowPanel](https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/dropshadowpanel?WT.mc_id=DT-MVP-5003010)
[UWP: Create shadow in XAML [duplicate]](https://stackoverflow.com/questions/46052953/uwp-create-shadow-in-xaml)