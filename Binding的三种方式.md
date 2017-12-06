## 1
```C#
Text="{Binding Name}"
```
Name为后台的属性   

## 2
```C#
Text="{Binding ElementName=XXX,Path=A.B.C.D….}"
```
ElementName选择控件名称    
Path是控件的属性（可以一直“点”，直到目标属性）    

## 3
```C#
Template="{StaticResource CheckBoxControlTemplate}"
```
CheckBoxControlTemplate为静态资源   