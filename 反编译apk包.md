## 安装
jdk     
apktool      

## 流程
#### 安装jdk
http://www.oracle.com/technetwork/java/javase/downloads/jdk10-downloads-4416644.html   
在环境变量中添加jdk/bin目录所在路径   
参考资料：https://blog.csdn.net/stewen_001/article/details/21102033     
#### 安装apktool
https://ibotpeaches.github.io/Apktool/install/   
#### 在windows下进行反编译   
window +R－＞打开 cmd 窗口   
运行 apktool 命令    
```
apktool d -f apk所在位置（准确到XXX.apk） -o 生成文件所在位置
```