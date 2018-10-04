```C#
string strHostName = System.Net.Dns.GetHostName();
//clientIPAddress是一个数组，可能有多个数据
var clientIPAddress = System.Net.Dns.GetHostAddresses(strHostName);
string clientip = clientIPAddress.GetValue(0).ToString();
```

#### 参考资料
https://www.c-sharpcorner.com/uploadfile/krishnasarala/find-client-ip-address-and-location-in-Asp-Net/