在VS IDE中安装C++相关组件，可以在`C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\Common7\Tools`（类似文件夹，VS版本不同而不同）中找到`spyxx.exe`    
也可以在VS中通过`工具`-`Spy++(+)`直接打开     

Spy++ 有两个版本。 第一个版本，名为 Spy++ (spyxx.exe)，用于显示发送到在 32 位进程中运行的窗口的消息。    
第二个版本，名为 Spy++（64 位）(spyxx_amd64.exe)，用于显示发送到在 64 位进程中运行的窗口的消息。   

Spy++用于监控窗口、 线程、 进程或 消息    

#### 注意
32位程序使用32位spy++`spyxx.exe`监测，64位程序使用64位spy++`spyxx_amd64.exe`监测，二者不能互通

## 参考资料
#### 安装
[Visual Studio Spy++ Download](https://social.msdn.microsoft.com/Forums/vstudio/en-US/c02ed9f1-fc88-4e24-bd4e-0e00cc4d24c2/visual-studio-spy-download?forum=visualstudiogeneral)     
[How do I get Spy++ with Visual Studio 2017?](https://stackoverflow.com/questions/43360339/how-do-i-get-spy-with-visual-studio-2017)    
     
#### 使用
[Spy++ 简介](https://docs.microsoft.com/zh-cn/visualstudio/debugger/introducing-spy-increment?view=vs-2019&WT.mc_id=DT-MVP-5003010)    
[spy++使用方法](https://jingyan.baidu.com/article/3a2f7c2e76584a26aed61174.html)     

#### 替代软件
Winspector:    
[chocolatey安装Winspector](https://chocolatey.org/packages/winspector)     
winspy    
SetWindowsHookEx()    