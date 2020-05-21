Oracle服务器与客户端的大版本需要一致才能连接成功   

## 配置Oracle Client
#### 下载
先下载与服务器版本对应的Oracle Client，并解压   
#### 设置环境变量
1.在`Path`中添加解压Oracle Client的路径，并放置在第一位   
![1](https://user-images.githubusercontent.com/19277908/82512935-1f187780-9b44-11ea-9ddd-bfd98de27e7e.png)      
2.添加两个环境变量   
变量：NLS_LANG   
值：AMERICAN_AMERICA.AL32UTF8   
![2](https://user-images.githubusercontent.com/19277908/82512939-22136800-9b44-11ea-8d4b-184f518f38e6.png)   
变量：TNS_ADMIN   
值：Oracle Client的路径   
![4](https://user-images.githubusercontent.com/19277908/82512946-2475c200-9b44-11ea-867d-995aef79fdda.png)   
#### 设置.ora文件
在Oracle Client文件夹下，有`sqlnet.ora`和`tnsnames.ora`       
sqlnet.ora是一些配置信息，包括如何选择数据库连接字符串，详情见[这里](https://www.cnblogs.com/thb-blog/p/7776941.html)     
tnsnames.ora设置数据库IP、端口号、协议等信息，可以设置多个连接   

## 配置PLSQL Developer
PLSQL Developer是一种连接Oracle数据库的工具   
下载并安装PLSQL Developer     
#### 配置Oracle Client的路径
打开PLSQL Developer，菜单栏选择`工具`-`首选项`  
在`连接`设置`Oracle主目录`和`OCI库`的路径   
`Oracle主目录`即Oracle Client的路径  
`OCI库`是`oci.dll`文件的路径，oci.dll在Oracle Client文件夹内       
设置如下    
![3](https://user-images.githubusercontent.com/19277908/82512944-23449500-9b44-11ea-99dd-5905a071ada8.png)   

#### 参考资料
[PLSQL连接Oracle的客户端配置](https://blog.csdn.net/weixin_44453392/article/details/101427125)   