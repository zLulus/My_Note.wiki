#### 遇到的问题
一个UWP应用，在开发机上TextBlock显示文字正常，文字为黑色，背景为白色，而在另外一台电脑上TextBlock的文字突然“消失”了    
我开始以为是分辨率的问题，导致TextBlock不在原有的位置上，后面仔细比较设置，发现TextBlock应该还在原来的位置     
后面发现两台电脑的windows主题不一样，开发机是浅色主题，另外一台是深色主题     
在深色主题中，TextBlock显示成了白色，和背景区分不出来了，所以导致文字“消失”    

#### 解决方案
全局设置应用的主题
```xml
public App()
{
    RequestedTheme = ApplicationTheme.Dark;//ApplicationTheme.Light;
    this.InitializeComponent();
}
```
`ApplicationTheme`枚举包括`Dark`和`Light`    
单独设置某控价的主题     
```xml
<TextBlock RequestedTheme="Dark">使用暗色系</TextBlock>
```

#### 参考资料
[颜色](https://docs.microsoft.com/zh-cn/windows/apps/design/style/color?WT.mc_id=DT-MVP-5003010)    
[Changing Theme in Windows 10 UWP App Programmatically](https://stackoverflow.com/questions/34554871/changing-theme-in-windows-10-uwp-app-programmatically)    
[Custom Themes in UWP Application](https://stackoverflow.com/questions/39533783/custom-themes-in-uwp-application)    