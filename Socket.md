## 基本概念
![socket2](https://user-images.githubusercontent.com/19277908/72693224-d4500a00-3b27-11ea-8c47-55fa6c80d399.jpg)     
![socket3](https://user-images.githubusercontent.com/19277908/72693225-d4500a00-3b27-11ea-8614-770d03a03192.jpg)    
#### 参考资料
[Socket通信原理](https://www.cnblogs.com/wangcq/p/3520400.html)

## server
```C#
//创建套接字
IPEndPoint ipe = new IPEndPoint(IPAddress.Parse(ipaddress), port);
//也可以使用IPAddress.Any，监听所有网络接口上的客户端活动
//https://docs.microsoft.com/en-us/dotnet/api/system.net.ipaddress.any?view=netframework-4.7.2
//一般来说，服务端套接字都是直接bind端口，不会显式指明ip地址
//否则切换了服务器还需要修改，或者也可以动态获取IP，但是没必要
IPEndPoint ipe2 = new IPEndPoint(IPAddress.Any, port);

Socket socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
socket.SetSocketOption(SocketOptionLevel.Socket, SocketOptionName.KeepAlive, true);
//https://www.codeproject.com/Articles/117557/Set-Keep-Alive-Values
//http://blog.stephencleary.com/2009/05/detection-of-half-open-dropped.html
SetTcpKeepAlive(socket, 600000, 1000);
//绑定端口和IP
socket.Bind(ipe);
//设置监听数
socket.Listen(10);
//连接客户端
await AsyncAccept(socket);
```
Tips:在站点中启动TCP服务，除了确保TCP服务Keep alive，也需要保证站点keep alive（IIS默认使用时才启动）     
[IIS keep alive](https://github.com/zLulus/My_Note/wiki/IIS-keep-alive)     

## client
```C#
//端口及IP
IPEndPoint ipe = new IPEndPoint(IPAddress.Parse(ipaddress), port);
//创建套接字
Socket client = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
//开始连接到服务器
client.BeginConnect(ipe,async asyncResult =>
{
	client.EndConnect(asyncResult);
	//向服务器发送消息
	await AsynSend(client, "你好我是客户端");
	await AsynSend(client, "第一条消息");
	await AsynSend(client, "第二条消息");
	//接受消息
	await AsynRecive(client);
}, null);
```

#### 示例代码
[示例代码](https://github.com/zLulus/NotePractice/tree/dev3/Console/CodeLibraryForDotNetCore/UseTcpSocket)