Oracle服务器与客户端的大版本需要一致才能连接成功

## 配置Oracle Client
####
先下载与服务器版本对应的Oracle Client，并解压
#### 设置环境变量
1.在`Path`中添加解压Oracle Client的路径，并放置在第一位

2.添加两个环境变量
变量：NLS_LANG
值：AMERICAN_AMERICA.AL32UTF8

变量：TNS_ADMIN
值：Oracle Client的路径
#### 添加.ora文件

## 配置PLSQL Developer
PLSQL Developer是
下载并安装PLSQL Developer
打开PLSQL Developer，菜单栏选择`工具`-`首选项`
在`连接`设置`Oracle主目录`和`OCI库`的路径
`Oracle主目录`即Oracle Client的路径
`OCI库`是`oci.dll`文件的路径，oci.dll在Oracle Client文件夹内    
设置如下


#### 参考资料
[PLSQL连接Oracle的客户端配置](https://blog.csdn.net/weixin_44453392/article/details/101427125)