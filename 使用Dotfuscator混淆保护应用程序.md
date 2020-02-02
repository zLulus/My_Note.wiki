## Dotfuscator简介
Dotfuscator的`适用范围`是.net应用，包括桌面程序，Xamarin等          
Dotfuscator Community 中包含的 .NET 模糊处理和其他应用程序保护功能的示例有：     
重命名 标识符，增加对已编译程序集实施反向工程的难度。    
防篡改 ：检测已遭篡改的应用程序的执行，并终止或响应已遭篡改的会话。   
防调试 ：检测向正在运行的应用程序附加的调试器，并终止或响应已遭调试的会话。   
防取得 root 权限的设备 ：检测应用程序是否在取得 root 权限的 Android 设备上运行，并终止或响应这些设备上的会话。   
应用程序到期行为 ：对生命周期结束日期进行编码，并终止已到期的应用程序会话。    
#### 官方资料     
[Dotfuscator官方资料](https://docs.microsoft.com/zh-cn/visualstudio/ide/dotfuscator/?view=vs-2019&WT.mc_id=DT-MVP-5003010)         

## 安装Dotfuscator
在VS 2019 Installer里面，在右侧`.net桌面`中可以找到`PreEmptive Protection - Dotfuscator`，安装      
打开VS 2019，在菜单栏`Tool`中找到`PreEmptive Protection - Dotfuscator Community`    
完成注册流程    
![1](https://user-images.githubusercontent.com/19277908/73607331-a26d8780-45ac-11ea-9a3f-df43a4a17366.png)    
![2](https://user-images.githubusercontent.com/19277908/73607332-a3061e00-45ac-11ea-8218-a783369840ca.png)    

## 混淆
[Getting Started](https://www.preemptive.com/dotfuscator/ce/docs/help/getting_started_gui.html)      
[Xamarin相关](https://www.preemptive.com/dotfuscator/ce/docs/help/getting_started_xamarin.html)    
按照官方步骤操作即可，简述如下    
1.项目添加`PreEmptive.Dotfuscator.Xamarin.targets`文件
保证Dotfuscator-Xamarin集成已包含在项目中
2.卸载项目，编辑.csproj文件
创建/找到`没有条件属性`的<PropertyGroup>
设置Dotfuscator具体配置的文件
```xml
<DotfuscatorXamarinConfigFileName>DotfuscatorConfig.xml</DotfuscatorXamarinConfigFileName>
```
设置Dotfuscator CLI的路径，即`dotfuscator.exe`路径
VS2019是C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\Common7\IDE\Extensions\PreEmptiveSolutions\DotfuscatorCE\dotfuscator.exe
```xml
<DotfuscatorXamarinCliPath>Dotfuscator CLI Path</DotfuscatorXamarinCliPath>
```
设置自动生成配置文件
```xml
<DotfuscatorXamarinGenerateNewConfigFile>true</DotfuscatorXamarinGenerateNewConfigFile>
```
仅在Release模式下启动Dotfuscator
```xml
<DotfuscatorXamarinEnabled Condition="'$(Configuration)' == 'Release'">true</DotfuscatorXamarinEnabled>
```
3.在使用Dotfuscator软件生成&编辑`DotfuscatorConfig.xml`    
具体设置:    
[Dotfuscator 使用图解教程](https://www.cnblogs.com/xiezunxu/articles/7228741.html)     
4.在项目根目录添加`DotfuscatorConfig.xml`的引用     
5.正常发布apk即可

## 反编译查看
[反编译apk包](https://github.com/zLulus/My_Note/wiki/%E5%8F%8D%E7%BC%96%E8%AF%91apk%E5%8C%85)
  
#### 相关资料
[C#使用Xamarin开发可移植移动应用进阶篇(9.混淆代码,防止反编译)](https://www.cnblogs.com/GuZhenYin/p/7463286.html)     
