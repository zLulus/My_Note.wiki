# 试图加载格式不正确的程序    
![](https://cloud.githubusercontent.com/assets/19277908/21501404/9aaf1c1c-cc82-11e6-85bd-f4e5a329d56a.png)
解决方法    
![](https://cloud.githubusercontent.com/assets/19277908/21501405/9aaf935e-cc82-11e6-8c7f-45ce1f84ee7b.png)

***
# HTTP 错误 500.19   
![](https://cloud.githubusercontent.com/assets/19277908/21501440/ece896d4-cc82-11e6-89bd-6843626f369f.png)
解决方法    
在控制面板————》程序————》启用或关闭windows功能————》Internet Infomation Service————》万维网服务————》应用程序开发功能————》里面一定要把Asp.Net *.*选上

***
# HTTP 错误 404.3   
![](https://cloud.githubusercontent.com/assets/19277908/21501489/56b464c6-cc83-11e6-83de-e938b4a6dc5f.png)
解决方法   
VS命令性工具，注册     
aspnet_regiis -i     
![](https://cloud.githubusercontent.com/assets/19277908/21501490/59c05238-cc83-11e6-8054-f927ba7bb3a8.png)
MIME映射   
![](https://cloud.githubusercontent.com/assets/19277908/21501492/5c889cb4-cc83-11e6-950b-5a601c5bc952.png)
![](https://cloud.githubusercontent.com/assets/19277908/21501495/5f0b5742-cc83-11e6-99f6-b7c8c15d73b1.png)

***
# 修改了WebInvoke这些，需要重新生成才能起效，报错404（Not Found）