`序列化是将对象状态转换为可保持或传输的形式的过程。` 序列化的补集是反序列化，`反序列化将流转换为对象。 `    
这些进程一起允许存储和传输数据。       

.NET 具有以下序列化技术：   
```
二进制序列化
XML 和 SOAP 序列化
JSON 序列化
```

## JSON序列化
多用于http协议的数据传输，比xml更省流量        
通用库有`Newtonsoft.Json`、`System.Text.Json`，二者对比见[如何从 Newtonsoft.json 迁移到 system.exception](https://docs.microsoft.com/zh-cn/dotnet/standard/serialization/system-text-json-migrate-from-newtonsoft-how-to?WT.mc_id=DT-MVP-5003010)      

#### 参考资料
[.NET 中的序列化](https://docs.microsoft.com/zh-cn/dotnet/standard/serialization?WT.mc_id=DT-MVP-5003010)