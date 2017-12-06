使用一个专用的 UI 线程来完成界面的操作和更新，这个线程会关联一个唯一的WPF Dispatcher 对象，用于调度按优先顺序排列的工作项队列。Application.Run() 实际上就是对 Dispatcher.Run() 的间接调用。    

WPF Dispatcher通过循环来处理工作项队列，这个循环通常被成为 "帧 (DispatcherFrame)"。Dispatcher.Run() 创建并启动这个帧，这也是 Application.Run() 启动消息循环的最终途径。   

![1](https://user-images.githubusercontent.com/19277908/33651726-d51b2476-daa1-11e7-8ca1-4e603ac8ebd1.png)   

![2](https://user-images.githubusercontent.com/19277908/33651727-d55edae0-daa1-11e7-972f-2611fd92395f.png)   

参考资料：   
http://developer.51cto.com/art/200912/174005.htm