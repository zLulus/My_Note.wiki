自己写程序调用sdk的环境配置类似     

#### 设置环境变量
`系统环境变量`-`Path`    
注意路径不能有中文    
![1](https://user-images.githubusercontent.com/19277908/77498590-eb70e800-6e47-11ea-853e-3aa4f23ed548.png)   
包含`Bin`(32位)和`Bin_x64`(64位)，截图还包含了SuperMap iDesktop的Bin文件夹   
![2](https://user-images.githubusercontent.com/19277908/77498591-ed3aab80-6e47-11ea-9b68-d64710cf6cb8.png)   

#### 获得许可
打开桌面程序，获得本地授权，或者登陆超图账号以获得授权         
安装授权许可，试用可以获得90天的许可    
![QQ图片20200329195622](https://user-images.githubusercontent.com/19277908/77848475-7fc6ac00-71b4-11ea-9314-b7f0f2dfb553.png)     
![QQ图片20200329195647](https://user-images.githubusercontent.com/19277908/77848479-89e8aa80-71b4-11ea-8137-bf9a8f8312a7.png)     
 
#### 项目设置
项目右键`属性`，调试Tab设置`工作目录`   
![3](https://user-images.githubusercontent.com/19277908/77498757-56baba00-6e48-11ea-85dd-e854338508d2.png)   
并且设置`解决方案平台`   
![4](https://user-images.githubusercontent.com/19277908/77498763-58847d80-6e48-11ea-99f0-c80600ecc736.png)   
工作目录有`Bin`(32位)和`Bin_x64`(64位)，解决方案平台有`x86`和`x64`，匹配设置32位或者64位    

#### 参考资料
[未能加载文件或程序集](http://ask.supermap.com/7827)    
[未能加载文件或程序集“SuperMap.Data.dll”](https://blog.csdn.net/weixin_33690367/article/details/94014176)    
