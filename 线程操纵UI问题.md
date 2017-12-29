WPF只允许UI线程修改UI，其他线程必须通过Invoke、委托（安全性）    
Winform可以开启/关闭“只允许UI线程修改UI”   
 
#### 在WPF中非UI线程修改UI的方法
非UI线程直接修改UI，会报错    
```
System.InvalidOperationException:“调用线程无法访问此对象，因为另一个线程拥有该对象。”
```
正确的做法是    
```C#
Task t = new Task(() =>
{
    NameLabel.Dispatcher.Invoke(new Action(delegate
    {
        NameLabel.Content = "我用UI线程修改了NameLabel的文字";
    }));
});
t.Start();
```
![1](https://user-images.githubusercontent.com/19277908/33649773-257b3026-da9a-11e7-99ba-bd15ca0823e1.png)    

##### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ChangeUI