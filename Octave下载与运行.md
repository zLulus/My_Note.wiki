### 下载与运行
windows系统的下载地址是:   
https://www.gnu.org/software/octave/download.html   
有安装版，有免安装版   
![1](https://user-images.githubusercontent.com/19277908/32362606-b10c0dae-c0a5-11e7-8903-0fda21a7b04f.png)   
我下载的是免安装版，之后解压，在bin目录下找到启动程序   
octave-gui.exe是含UI的IDE   
octave-cli-4.2.1.exe是不含UI的控制台IDE   
![2](https://user-images.githubusercontent.com/19277908/32362607-b17b7216-c0a5-11e7-811e-e0995ad6b80f.png)   

### 查看帮助
1.显示当前Octave会话中可用的所有运算符，关键字，内置函数和可加载函数   
另一种方法是使用lookfor函数搜索文档   
```Octave
help --list
```
使用：-- less -- (f)orward, (b)ack, (q)uit   
f，b用于翻页，q取消返回   
2.显示某个命令的帮助文档，比如plot   
```Octave
help plot
```
详细的官方文档：   
https://www.gnu.org/software/octave/doc/interpreter/Getting-Help.html#Getting-Help   

### 编辑和重新发布以前的命令
在Octave提示符下，您可以使用Emacs或vi风格的编辑命令调用，默认键绑定使用Emacs样式命令   
要调用上一个命令，请按Control-p（简写为C-p）,这样做通常会带回上一行的输入   
C-n将显示下一行输入  
C-b将光标向后移动  
C-f将光标向前移动  
......
详细的官方文档：   
https://www.gnu.org/software/octave/doc/interpreter/Command-Line-Editing.html#Command-Line-Editing   
