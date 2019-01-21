## ping(网络诊断工具)
ping是Windows、Unix和Linux系统下的一个命令   
ping也属于一个通信协议，是TCP/IP协议的一部分   
利用“ping”命令可以检查网络是否连通，可以很好地帮助我们分析和判定网络故障,用来作为可用性的检查  
应用格式：ping空格IP地址  或者    ping空格域名  
#### 举例
```
C:\Users\xxx>ping baidu.com

Pinging baidu.com [123.125.115.110] with 32 bytes of data:
Request timed out.
Reply from 123.125.115.110: bytes=32 time=52ms TTL=49
Reply from 123.125.115.110: bytes=32 time=51ms TTL=49
Reply from 123.125.115.110: bytes=32 time=52ms TTL=49

Ping statistics for 123.125.115.110:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 51ms, Maximum = 52ms, Average = 51ms

C:\Users\xxx>ping 123.125.115.110

Pinging 123.125.115.110 with 32 bytes of data:
Reply from 123.125.115.110: bytes=32 time=51ms TTL=49
Reply from 123.125.115.110: bytes=32 time=51ms TTL=49
Request timed out.
Reply from 123.125.115.110: bytes=32 time=51ms TTL=49

Ping statistics for 123.125.115.110:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 51ms, Maximum = 51ms, Average = 51ms
```
原理：利用网络上机器IP地址的唯一性，给目标IP地址发送一个数据包，再要求对方返回一个同样大小的数据包来确定两台网络机器是否连接相通，时延是多少    
