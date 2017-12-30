xmlns=xml namespace 导入命名空间，相当于C#中的using   
xmlns有几种不同的形式
#### xmlns为url网址
一般是大公司，url固定    
```C#
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```  
#### xmlns为命名空间的引用    
（1）在同一程序集   
```C#
xmlns:local="clr-namespace:WpfDemo.DataContextAndItemSource"
``` 
（2）不在同一程序集   
需要表明是哪个程序集(assembly)   
```C#
xmlns:system="clr-namespace:System.IO;assembly=PresentationCore"
xmlns:system2="clr-namespace:System;assembly=PresentationCore"
```    
#### xmlns为第三方控件，根据文档来   
![5](https://user-images.githubusercontent.com/19277908/33643255-deb0ee2c-da78-11e7-88f1-00f5f8e93ba2.png)    
