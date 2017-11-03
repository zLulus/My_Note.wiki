### 下载与运行
windows系统的下载地址是:   
https://www.gnu.org/software/octave/download.html   
有安装版，有免安装版   
我下载的是免安装版，之后解压，在bin目录下找到启动程序   
octave-gui.exe是含UI的IDE   
octave-cli-4.2.1.exe是不含UI的控制台IDE   

### 矩阵
1.用逗号或者空格分隔一行内的数据，用分号或者回车分隔行
```Octave
A = [ 1, 1, 2; 3, 5, 8; 13, 21, 34 ]
```
输出结果如下：
```Octave
A =
    1    1    2
    3    5    8
   13   21   34
```
2.创建三行两列的矩阵，每个数据是介于0~1的随机数
```Octave
B = rand (3, 2)
```
```Octave
B =
   0.20491   0.74445
   0.96164   0.55638
   0.94840   0.69130
```
3.对矩阵的每个数字进行比较
将A矩阵的每一个数字与3进行比较，如果3大于这个数字，输出1（true），如果3小于这个数字，输出0(false)
```Octave
3>A
```
输出结果如下：
```Octave
ans =
  1  1  1
  0  0  0
  0  0  0
```
4.乘法
```Octave
C = A * B
```
输出结果如下：
```Octave
C =
    3.0633    2.6834
   13.0101   10.5456
   55.1038   44.8660
```
5.逆矩阵
```Octave
A'
```
输出结果如下：
```Octave
ans =
    1    3   13
    1    5   21
    2    8   34
```

### 官方学习文档
https://www.gnu.org/software/octave/doc/interpreter/