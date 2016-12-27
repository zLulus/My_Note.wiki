Uri+方法（GetData）+ ? + key=value & key=value ……


?表示允许不存在，即key可以是不存在的（服务器不接收）

value可以为空，即    
…?name=&password=123

键值对之间用&（与符号）连接

key之间可以对调位置，无影响，即    
…?name=zl&password=123     
…?password=123&name=zl     


***
WCF Rest风格     
UriTemplate采用"方法名/{参数名}"方式     
不再使用键值对方式，不支持    


***
例子
![](https://cloud.githubusercontent.com/assets/19277908/21501047/8a5e2a90-cc7f-11e6-9c99-5d6a406c8677.png)  
访问：http://localhost:8733/Design_Time_Addresses/WcfService/Service1/GetEventsByJournalID/1?startLocation=1&endLocation=2    