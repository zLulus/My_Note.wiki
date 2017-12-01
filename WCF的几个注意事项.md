### wcf托管服务注意的问题
加上项目分为客户端-WCF服务-数据库三层   
wcf一直出现异常，说没有初始化啊之类的，如果你的逻辑代码确定没有问题的话，思考是不是wcf的配置文件(app.config)出了问题   
由于wcf，逻辑层，数据库层是同域的，虽然都引用了，但是需要在配置文件里面也需要修改   
<img width="300" alt="1" src="https://user-images.githubusercontent.com/19277908/33465745-7b4cc0b0-d684-11e7-9893-a15be1e2e2fa.png">   
```
需要把逻辑层的，数据库层的app.config拷贝到wcf的app.config里面（wcf是主线部分，客户端通过wcf来访问）   
```
但是！！！拷贝的时候虽然不懂得全部拷贝过来，简单粗暴，还是稍微注意一下结构   
![2](https://user-images.githubusercontent.com/19277908/33465762-8cf9ba98-d684-11e7-8fb7-7337b1a7e159.png)  

### 注意区分WCF服务库和WCF服务应用程序
![3](https://user-images.githubusercontent.com/19277908/33465778-a42518e8-d684-11e7-8e36-21a46e33f9ca.png)  
为什么会出来一个wcf测试客户端呢？（不是应该有一个登陆界面，然后输入什么一大片）  
原因是选择wcf服务的时候：   
![4](https://user-images.githubusercontent.com/19277908/33465786-b6e04980-d684-11e7-8fac-cd03e705f576.png)  
我选择的是第一个，生成之后是一个.dll文件，如果选用第二个.exe程序（可以直接运行）就会像预期那样直接登陆，有好处也有坏处，最好是选用第一种，因为可以基于web，windows托管都可以  
