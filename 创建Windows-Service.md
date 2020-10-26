基本参照[使用C#创建Windows服务](https://www.cnblogs.com/cncc/p/7170951.html)，添加了部分内容    
# 目录
[概念](#概念)     
[创建Windows Service](#创建windows-service)   
[可视化管理Windows Service](#可视化管理windows-service)    
[调试](#调试)   
[示例代码](#示例代码)      

## 概念
Windows服务是运行在windows后台指定用户下（默认System）的应用程序，它没有标准的UI界面    
可以设置服务是否与操作系统一起启动，一起关闭。支持三种方式：１)`自动启动`2)`手动启动`３)`禁用`     

## 创建Windows Service
选择C#标签的Windows Service项目，并创建     
![1](https://user-images.githubusercontent.com/19277908/60756580-84c44980-9fee-11e9-9439-ee925ef8883e.png)   
![2](https://user-images.githubusercontent.com/19277908/60756581-855ce000-9fee-11e9-8a67-83003bdca421.png)    
初始结构目录如下    
![3](https://user-images.githubusercontent.com/19277908/60756582-855ce000-9fee-11e9-94b1-a99b6c1d355f.png)    
修改Service1为TimingService   
双击TimingService.cs，如图所示    
![4](https://user-images.githubusercontent.com/19277908/60756608-d076f300-9fee-11e9-84eb-47571d980f4c.png)    
点击末尾的`switch to code view`进入代码编辑页面     
```C#
public partial class TimingService : ServiceBase
{
	public TimingService()
	{
		InitializeComponent();
	}

	protected override void OnStart(string[] args)
	{
	}

	protected override void OnStop()
	{
	}
}
```
在OnStart和OnStop方法中写上服务启动、停止需要完成的工作     
这里我们写一个计时器，每分钟录入一条日志，在此不赘述，可以看示例代码了解    
在设计界面右键菜单栏，点击`Add Installer`     
![5](https://user-images.githubusercontent.com/19277908/60756647-7cb8d980-9fef-11e9-8398-b4c18c31b32d.png)     
出现两个组件，`serviceProcessInstaller1`和`serviceInstaller1`，对它们的属性进行修改    
#### serviceInstaller1
![6](https://user-images.githubusercontent.com/19277908/60756670-eafd9c00-9fef-11e9-8673-3d4b3a29b633.png)    
ServiceName改为TimingService，是在windows service列表里面的服务名称   
Description改为"一个计时器"，这里设置的是在windows service列表里面的服务描述   
StartType默认为Manual(手动)    
相关资料：     
[ServiceInstaller Class](https://docs.microsoft.com/zh-cn/dotnet/api/system.serviceprocess.serviceinstaller?view=netframework-4.8)     

#### serviceProcessInstaller1     
![7](https://user-images.githubusercontent.com/19277908/60756695-4596f800-9ff0-11e9-9319-8d954217aa4d.png)    
将Account改为`LocalSystem`    
右键项目点击`生成`，在`\bin\Debug`目录下生成MyWindowsService.exe   
至此，Windows Service创建完毕   
相关资料：    
[ServiceProcessInstaller Class](https://docs.microsoft.com/zh-cn/dotnet/api/system.serviceprocess.serviceprocessinstaller?view=netframework-4.8)     

## 可视化管理Windows Service
创建一个Windows Form项目`MyWindowsService.Client`    
![8](https://user-images.githubusercontent.com/19277908/60756758-1a60d880-9ff1-11e9-9788-e1aa83fe521f.png)    
在窗体内添加四个按钮，分别为安装服务、启动服务、停止服务及卸载服务    
![9](https://user-images.githubusercontent.com/19277908/60756805-b854a300-9ff1-11e9-9ab3-d3fa73871e06.png)   
引入System.ServiceProcess.dll和System.Configuration.Install.dll，完善相关功能    
```C#
//需要引用MyWindowsService项目
string serviceFilePath = $"{Application.StartupPath}\\MyWindowsService.exe";
//这里是设置的serviceName，不是项目名称或者生成的exe的名称
string serviceName = "TimingService";

/// <summary>
/// 安装服务
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
private void InstallButton_Click(object sender, EventArgs e)
{
	if (this.IsServiceExisted(serviceName))
		this.UninstallService(serviceName);
	this.InstallService(serviceFilePath);
}

/// <summary>
/// 启动服务
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
private void StartButton_Click(object sender, EventArgs e)
{
	if (this.IsServiceExisted(serviceName))
		this.ServiceStart(serviceName);
}

/// <summary>
/// 停止服务
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
private void StopButton_Click(object sender, EventArgs e)
{
	if (this.IsServiceExisted(serviceName)) this.ServiceStop(serviceName);
}

/// <summary>
/// 卸载服务
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
private void UninstallButton_Click(object sender, EventArgs e)
{
	if (this.IsServiceExisted(serviceName))
	{
		this.ServiceStop(serviceName);
		this.UninstallService(serviceFilePath);
	}
}

//判断服务是否存在
private bool IsServiceExisted(string serviceName)
{
	ServiceController[] services = ServiceController.GetServices();
	foreach (ServiceController sc in services)
	{
		if (sc.ServiceName.ToLower() == serviceName.ToLower())
		{
			return true;
		}
	}
	return false;
}

//安装服务
private void InstallService(string serviceFilePath)
{
	using (AssemblyInstaller installer = new AssemblyInstaller())
	{
		installer.UseNewContext = true;
		installer.Path = serviceFilePath;
		IDictionary savedState = new Hashtable();
		installer.Install(savedState);
		installer.Commit(savedState);
	}
}

//卸载服务
private void UninstallService(string serviceFilePath)
{
	using (AssemblyInstaller installer = new AssemblyInstaller())
	{
		installer.UseNewContext = true;
		installer.Path = serviceFilePath;
		installer.Uninstall(null);
	}
}
//启动服务
private void ServiceStart(string serviceName)
{
	using (ServiceController control = new ServiceController(serviceName))
	{
		if (control.Status == ServiceControllerStatus.Stopped)
		{
			control.Start();
		}
	}
}

//停止服务
private void ServiceStop(string serviceName)
{
	using (ServiceController control = new ServiceController(serviceName))
	{
		if (control.Status == ServiceControllerStatus.Running)
		{
			control.Stop();
		}
	}
}
```
为了后续管理服务方便，在MyWindowsService.Client引用MyWindowsService       
#### 获得管理员权限    
需要使用Administrator的权限才能安装服务    
在MyWindowsService.Client项目中右键添加文件`应用程序清单`     
![10](https://user-images.githubusercontent.com/19277908/60756885-d078f200-9ff2-11e9-8f75-00a231f27996.png)     
将原来的内容     
```xml
<requestedExecutionLevel level="asInvoker" uiAccess="false" />
```
改为下面的内容      
```xml
<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
```
以管理员身份启动程序的相关资料：     
[How do I force my .NET application to run as administrator?](https://stackoverflow.com/questions/2818179/how-do-i-force-my-net-application-to-run-as-administrator)         
之后重新生成MyWindowsService.Client，在\bin\Debug文件夹下打开MyWindowsService.Client.exe     
使用MyWindowsService.Client.exe安装并启动MyWindowsService.exe     
![11](https://user-images.githubusercontent.com/19277908/60756951-9d832e00-9ff3-11e9-9430-7639f19ed826.png)    
可以右键服务点击`属性`进行管理     
![12](https://user-images.githubusercontent.com/19277908/60756960-cb687280-9ff3-11e9-9c11-980b36880496.png)     

## 调试
很多种方式，    
1.添加一个控制台程序调用业务方法调试    
2.打日志调试   
3.附加到进程调试    
4.官方给的方式，很简单    
[如何：调试 Windows 服务应用程序](https://docs.microsoft.com/zh-cn/dotnet/framework/windows-services/how-to-debug-windows-service-applications)      
1、3、4适合跟进调试，2适合长期测试并查看问题     

#### 示例代码     
[示例代码](https://github.com/zLulus/NotePractice/blob/dev3/WindowsService)     

#### 参考资料
[使用C#创建Windows服务](https://www.cnblogs.com/cncc/p/7170951.html)     
[如何：创建 Windows 服务](https://docs.microsoft.com/zh-cn/dotnet/framework/windows-services/how-to-create-windows-services)           