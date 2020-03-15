WPF只允许UI线程修改UI，其他线程必须通过Invoke、委托（安全性）    
Winform可以开启/关闭“只允许UI线程修改UI”   
 
## 在WPF中非UI线程修改UI的方法:Dispatcher
非UI线程直接修改UI，会报错    
```
System.InvalidOperationException:“调用线程无法访问此对象，因为另一个线程拥有该对象。”
```
正确的做法是使用`Dispatcher`    
Dispatcher简单暴力，适合小工作量的修改一些界面内容     
长期后台工作应该考虑使用`BackgroundWorker`，有很多相关功能库     
```C#
Task t = new Task(() =>
{
	//wrong
	//NameLabel.Content = "我用非UI线程修改NameLabel的文字，失败了";

	NameLabel.Dispatcher.Invoke(new Action(delegate
	{
		NameLabel.Content = "我用UI线程修改了NameLabel的文字";
	}));
	Thread.Sleep(5000);
	this.Dispatcher.Invoke(new Action(() =>
	{
		NameLabel.Content = "我用UI线程修改了NameLabel的文字-2";
	}));
	Thread.Sleep(5000);
	this.Dispatcher.BeginInvoke(new Action(() =>
	{
		NameLabel.Content = "我用UI线程修改了NameLabel的文字-3";
	}));
});
t.Start();
``` 

Dispatcher使用一个专用的 UI 线程来完成界面的操作和更新，这个线程会关联一个唯一的WPF Dispatcher 对象，用于调度按优先顺序排列的工作项队列。Application.Run() 实际上就是对 Dispatcher.Run() 的间接调用。    

WPF Dispatcher通过循环来处理工作项队列，这个循环通常被成为 "帧 (DispatcherFrame)"。Dispatcher.Run() 创建并启动这个帧，这也是 Application.Run() 启动消息循环的最终途径。   

![1](https://user-images.githubusercontent.com/19277908/33651726-d51b2476-daa1-11e7-8ca1-4e603ac8ebd1.png)   

![2](https://user-images.githubusercontent.com/19277908/33651727-d55edae0-daa1-11e7-972f-2611fd92395f.png)   

#### 参考资料   
[线程处理模型](https://docs.microsoft.com/zh-cn/dotnet/framework/wpf/advanced/threading-model?WT.mc_id=DT-MVP-5003010)     

##### 示例代码
[ChangeUI](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ChangeUI)     