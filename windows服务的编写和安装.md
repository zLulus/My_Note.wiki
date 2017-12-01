### windows服务的编写
1.要添加的引用  
```
using System.ServiceProcess;
using System.ServiceModel ;
using WcfServiceLibraryAgain;//自己写的WCF服务的名称
```
2.写windows服务  
```
public partial class MainService : ServiceBase
{
    ServiceHost host;
    
    public MainService()
    {
        InitializeComponent();
    }

    protected override void OnStart(string[] args)
    {
        Type serviceType = typeof(Service1);//托管REST或非REST服务，方式一样。Service1就是要托管的wcf服务的类
        host = new ServiceHost(serviceType);
        host.Open();
    }
}
```
注意：要将WCF中的配置文件拷贝到windows服务程序的配置文件中。（这点很重要）  

### 手动安装windows服务
1.将Windows服务程序切换到设计视图， 右击设计视图选择“添加安装程序”  
<img width="189" alt="1" src="https://user-images.githubusercontent.com/19277908/33465219-77b31998-d681-11e7-93c9-d48e01e9d6ac.png">  
<img width="416" alt="2" src="https://user-images.githubusercontent.com/19277908/33465220-77f44256-d681-11e7-9daa-c634bfcfe80b.png">  
2.切换到刚被添加的ProjectInstaller的设计视图  
设置serviceInstaller1组件的属性：  
    1) ServiceName = 服务名称  
    2) StartType = Automatic ，即自动，Manual是手动，剩下那个是禁用，不过这都不重要，安装好后再服务管理器中可以很方便的设置。  
 设置serviceProcessInstaller1组件的属性   
    1) Account = LocalSystem，账户一般设置为本地系统  
DisPlayName中设置的名字即你打开服务管理器中服务的名称，我这里叫MyService1  
然后重新生成一下  
3.右键点击开始按钮，选择命令提示符（管理员）（A），也就是以管理员身份运行cmd,按如下路径找到对应安装服务的程序C-windows-Microsoft.NET-Framework-v4.0.30319-InstallUtil.exe，在cmd中输入 cd  C:\Windows\Microsoft.NET\Framework\v4.0.30319(即InstallUtil.exe的路径，在其属性中拷贝，必需右键粘贴)，回车运行(注意cd 后要留空格)  
<img width="299" alt="3" src="https://user-images.githubusercontent.com/19277908/33465241-a7a34858-d681-11e7-8524-6f64ccd1347e.png">  
右键解决方案，选择在资源管理器中打开文件夹，找到要安装的windows服务的exe文件，WindowService1-bin-Debug，拷贝其路劲，然后再cmd中继续输入命令InstallUtil.exe+空格+路径（注意路径要完整，Debug后还要加上\名称.exe）,然后回车运行完成安装，关键截图如下:  
<img width="318" alt="4" src="https://user-images.githubusercontent.com/19277908/33465255-ba7ee46e-d681-11e7-892f-a2a68af03b19.png">  
<img width="305" alt="5" src="https://user-images.githubusercontent.com/19277908/33465268-d8940330-d681-11e7-89bd-bb00e6ac02ef.png">  
<img width="209" alt="6" src="https://user-images.githubusercontent.com/19277908/33465269-d8cd676a-d681-11e7-9b05-207c84472558.png">  
<img width="324" alt="7" src="https://user-images.githubusercontent.com/19277908/33465270-d90c608c-d681-11e7-8d69-09469e134e64.png">  
至此服务已安装成功！打开服务管理器查看服务是否存在。  
<img width="319" alt="8" src="https://user-images.githubusercontent.com/19277908/33465340-557bb974-d682-11e7-86f5-ddcf00a891d8.png">  

### 手动卸载windows服务
如果觉得写的服务有问题或者是其他原因想卸载服务，在cmd中与安装是几乎相同的，第一步完全以样，第二步的命令变为InstallUtil.exe +空格+ –u +路径（注意路径要完整，Debug后还要加上\名称.exe）  
<img width="318" alt="9" src="https://user-images.githubusercontent.com/19277908/33465376-88ed461a-d682-11e7-9d64-2d1c9ebd4916.png">  
补充：还可以用VS自带的工具完成服务的安装与下载，这时不需要做cmd中的第一步，直接到第二步就可以了，要方便一点，卸载时该用命令\u,下面详细说一下用VS自带的工具怎么卸载服务:  
<img width="683" alt="10" src="https://user-images.githubusercontent.com/19277908/33465403-ab0eb706-d682-11e7-8384-2e3a51990984.png">  
<img width="301" alt="11" src="https://user-images.githubusercontent.com/19277908/33465404-ab4b8302-d682-11e7-8eb4-16d4f2d77006.png">  
这时要注意还是要以管理员身份运行  
<img width="335" alt="12" src="https://user-images.githubusercontent.com/19277908/33465419-bf494e84-d682-11e7-9cbf-d9d5defd8568.png">  
安装几乎相同，就不用说了！  
总结：手动安装是服务安装最老旧的方法，我们不能一直用这个方法，但是学会了手动安装会让我们对服务的装原理更了解一些，对写自动安装与卸载还是有帮助的，希望对大家有所帮助!  