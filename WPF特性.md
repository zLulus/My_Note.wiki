## WPF 的主要组件
![wpf-architect1](https://user-images.githubusercontent.com/19277908/76699404-06ec2e00-66a5-11ea-8148-6f0c739dadb1.png)   
关系图（PresentationFramework、PresentationCore 和 milcore）的红色部分是 WPF 的主要代码部分    
在这些组件中，只有一个是`非托管组件 - milcore`。 Milcore 以非托管代码编写，以便实现与 `DirectX` 的紧密集成。

## 特性
图形服务、用户界面 、图像、文字、动画    
互操作性   
数据绑定    

#### 参考资料
[WPF 体系结构](https://docs.microsoft.com/zh-cn/dotnet/framework/wpf/advanced/wpf-architecture?WT.mc_id=DT-MVP-5003010)