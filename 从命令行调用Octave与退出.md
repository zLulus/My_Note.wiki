### 调用方式
1.启动程序Octave  
Octave从终端读取命令，直到你退出  
2.在命令行中指定文件的名称，并且Octave将从命名文件读取并执行命令，然后在完成后退出  

#### 启动文件
https://www.gnu.org/software/octave/doc/interpreter/Startup-Files.html#Startup-Files  

#### 相关资料
参考资料：  
https://www.gnu.org/software/octave/doc/interpreter/Invoking-Octave-from-the-Command-Line.html#Invoking-Octave-from-the-Command-Line  
完整的命令选项：  
https://www.gnu.org/software/octave/doc/interpreter/Command-Line-Options.html#Command-Line-Options  

### 退出Octave
使用exit或quit命令启动关闭（它们是等效的）  
与启动类似，Octave具有可由用户脚本文件自定义的关机过程   
在关闭期间，Octave将在功能加载路径中搜索脚本文件finish.m。 保存所有工作区变量或清理临时文件的命令可能放在那里。 
关闭时执行的其他功能，可以通过atexit进行注册。
#### 相关资料
https://www.gnu.org/software/octave/doc/interpreter/Quitting-Octave.html#Quitting-Octave