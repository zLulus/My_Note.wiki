# ApkToolPlus
实测，棒棒哒    
下载[ApkToolPlus_1.0.jar](https://github.com/linchaolong/ApkToolPlus/tree/master/release)      
在cmd执行下面命令打开GUI     
```
java -jar ApkToolPlus_1.0.jar
```
[github源代码](https://github.com/linchaolong/ApkToolPlus)   
[相关介绍](https://blog.csdn.net/qq_30983519/article/details/78646749)     

# classyshark
https://github.com/google/android-classyshark/releases    
下载下来之后是一个可执行的jar文件，在终端执行`java -jar classyshark.jar`即可打开图形化界面。在打开的图形操作界面中拖入待目标apk，即可展示出反编译之后的结果。   

# jeb
官网    
https://www.pnfsoftware.com/    

# apktool   
## 需要环境
jdk     
apktool      
## 流程
#### 安装jdk
http://www.oracle.com/technetwork/java/javase/downloads/jdk10-downloads-4416644.html   
在环境变量中添加jdk/bin目录所在路径   
参考资料：https://blog.csdn.net/stewen_001/article/details/21102033     
#### 安装apktool
https://ibotpeaches.github.io/Apktool/install/   
下载apktool.bat，下载apktool.jar     
将二者放到用户有权限的目录，执行cmd    
#### 在windows下进行反编译   
打开cmd窗口，保证当前目录就是apktool所在目录，直接执行   
```
apktool XXX.apk
```
反编译
```
apktool d XXX.apk
```
重新编译，填写文件夹名称
```
apktool b XXX
```

# 参考资料
https://www.jianshu.com/p/9e0d1c3e342e   