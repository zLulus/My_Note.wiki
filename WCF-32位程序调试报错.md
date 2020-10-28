未能加载文件或程序集“XXXXXX”或它的某一个依赖项。试图加载格式不正确的程序。

引用了32位的类库

VS无法调试x86的wcf服务的问题：
解决方案
1.自托管WCF类库，不使用VS提供的工具
2.更改C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional\Common7\IDE（类似目录）下的`WcfSvcHost.exe`和`WcfTestClient.exe`文件
`WcfSvcHost.exe`和`WcfTestClient.exe`文件默认为64位（64位计算机），通过命令行将其修改为32位的，即可调试32位的wcf服务
先备份64位的`WcfSvcHost.exe`和`WcfTestClient.exe`
打开VS的Command Prompt（一种打开方式是在VS->Tool->Command Line->Developer Command Prompt）
执行下面的命令
```cmd
cd C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional\Common7\IDE
corflags /32BIT+ /FORCE WcfSvcHost.exe
corflags /32BIT+ /FORCE WcfTestClient.exe
```

#### 参考资料
[How do I compile a WCF Service Library in 32-bit mode?](https://stackoverflow.com/questions/3755033/how-do-i-compile-a-wcf-service-library-in-32-bit-mode)     
[Debugging a WCF Service Using a 32 Bit Dll](https://coding.abel.nu/2012/04/debugging-a-wcf-service-using-a-32-bit-dll/)