## 引用
```
Microsoft.AspNet.SignalR
```

## 服务器
#### 自定义Connection
```C#
public class BarrageConnection : PersistentConnection
{
    protected override Task OnReceived(IRequest request, string connectionId, string data)
    {
        //在这里可以做自己的业务处理，比如把弹幕存进redis等等
        return Connection.Broadcast(data, connectionId);
    }
}
```
#### Map SignalR
```C#
[assembly: OwinStartup(typeof(BarrageDemo2.Website.Startup))]
namespace BarrageDemo2.Website
{
    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.MapSignalR<BarrageConnection>("/barrageConnection");
        }
    }
}
```

## 客户端


#### 示例代码

#### 参考资料
Microsoft.AspNet.SignalR介绍，用于任何即时性的功能           
https://docs.microsoft.com/en-us/aspnet/signalr/overview/getting-started/introduction-to-signalr      