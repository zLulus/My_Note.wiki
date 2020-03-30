## 引用
```
System.Windows.Forms
WindowsFormsIntegration
SuperMap.Mapping
```

## 使用
前端xaml
```xml
<Window xmlns:wfi="clr-namespace:System.Windows.Forms.Integration;assembly=WindowsFormsIntegration">
	<wfi:WindowsFormsHost x:Name="hostMapControl"></wfi:WindowsFormsHost>
</Window>
```
后端代码加载Map
```C#
private Workspace showMapWorkspace;
private MapControl showMapControl;

showMapWorkspace = new Workspace();
showMapWorkspace.Open(new WorkspaceConnectionInfo(@"path.smwu"));

showMapControl = new MapControl();
showMapControl.Action = SuperMap.UI.Action.Pan;
//必须设置
showMapControl.Map.Workspace = showMapWorkspace;
showMapControl.Map.Open(showMapWorkspace.Maps[0]);

//赋值给前端控件hostMapControl
hostMapControl.Child = showMapControl;
```

## 示例代码
[LoadMap](https://github.com/zLulus/NotePractice/blob/dev3/WPF/SuperMapWpfDemo/LoadMapWindow.xaml.cs)    
官方示例在`\SampleCode\Constrols\ControlsInteractionWPF\ControlsInteractionWPF.csproj`    