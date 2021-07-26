之前有一个项目需要多等待一会儿，默认的请求超时时间是不够的，所以我设置了`Timeout`，但结果并没有像我想象中那样运行，请求依然在短时间内断开了     
然后我搜索了`HttpWebResponse timeout not work`，才发现原来我认为的超时和实际上需要设置的参数是不匹配的，这里记录一下

根据[HttpWebRequest's Timeout and ReadWriteTimeout — What do these mean for the underlying TCP connection?](https://stackoverflow.com/questions/7250983/httpwebrequests-timeout-and-readwritetimeout-what-do-these-mean-for-the-unde)说的：    
HttpWebRequest.Timeout是是`尝试建立连接所花费的时间`，其中不包括DNS解析时间   
HttpWebRequest.ReadWriteTimeout是是`建立连接后尝试读取或写入数据所花费的时间`，需要注意的是，此超时仅在服务器接受请求后才开始    
在同步请求时，TCP 连接在超时时关闭   
在异步请求时，这些超时设置没有作用    
所以其实我应该设置的是`ReadWriteTimeout`，官方资料在[这里-HttpWebRequest 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.net.httpwebrequest?view=net-5.0&WT.mc_id=DT-MVP-5003010)    
Mark Mark ~