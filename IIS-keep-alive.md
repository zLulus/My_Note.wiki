被坑了一次，一个定时任务，在本地调试怎么都是ok的，放到服务器上隔一会儿就被shut down，打出来的日志也是服务被中断，一直在代码层面和框架层面找了很久的问题，最后和小伙伴讨论，才被提示，是IIS回收了_(:з」∠)_    

保持IIS站点活跃，操作如下：   
1.安装IIS应用程序初始化功能'Application Initialization'   
![1](https://user-images.githubusercontent.com/19277908/56872904-c7066300-6a60-11e9-9a8d-06df3e262bb3.png)   
2.站点高级设置，设置预加载=true   
![2](https://user-images.githubusercontent.com/19277908/56872905-c79ef980-6a60-11e9-95f0-bc726de3db78.png)   
3.对应应用程序池高级设置，设置启动模式=AlwaysRunning   
![3](https://user-images.githubusercontent.com/19277908/56872906-c8d02680-6a60-11e9-8bb7-cb4c78429ec9.png)    

#### 参考资料
[IIS keep website alive](https://www.nickedeye.com/iis-keep-website-alive-always-running/)   
[Fixing slow initial load for IIS](https://stackoverflow.com/questions/13386471/fixing-slow-initial-load-for-iis)