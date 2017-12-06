#### 新建资源文件
![1](https://user-images.githubusercontent.com/19277908/33640102-9419beca-da69-11e7-861e-10ed930f57f1.png)  
#### 写资源文件
![2](https://user-images.githubusercontent.com/19277908/33640104-9454c448-da69-11e7-9fa7-35254ad1cf31.png)  
#### 引用资源
![3](https://user-images.githubusercontent.com/19277908/33640105-94924994-da69-11e7-8a99-424fd2964e44.png)  

```C#
<!--App.xaml（WPF原生默认style.xaml，不同框架有所不同）-->
<Application x:Class="MAS.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Resources/Dictionary1.xaml"/>
                <ResourceDictionary Source="Resources/Dictionary_Storyborad.xaml"/>
                <ResourceDictionary Source="Resources/Generic.xaml"></ResourceDictionary>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>

<!--相对路径-->
<ResourceDictionary Source="Resources/Dictionary1.xaml"/>
```