```C#
[ApiController]
[Route("[controller]")]
public class JsonConverterTestController: ControllerBase
{
    [HttpGet]
    public IEnumerable<long> Get([FromQuery]GetLongListRequest request)
    {
        return request.LongList;
    }
}
```
GetLongListRequest如下：
```C#
public class GetLongListRequest
{
    public IEnumerable<long> LongList { get; set; }
}
```
访问
```
http://localhost:5000/JsonConverterTest?request.LongList=332&request.LongList=123&request.LongList=456
```
赋值`request.LongList`

给request别名
```
public IEnumerable<long> Get([FromQuery(Name = "aaa")]GetLongListRequest request)
```
访问改为
```
http://localhost:5000/JsonConverterTest?aaa.LongList=332&aaa.LongList=123&aaa.LongList=456
```

#### 示例代码


#### 参考资料
[How to pass array of strings as an input parameter with HttpGet request ?](https://forums.asp.net/t/2145420.aspx?How+to+pass+array+of+strings+as+an+input+parameter+with+HttpGet+request+)