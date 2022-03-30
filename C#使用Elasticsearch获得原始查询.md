在`OnRequestCompleted`方法中可以获得原始查询和查询结果
关键代码如下
```C#
ElasticClient elasticClient = new ElasticClient(new ConnectionSettings(new Uri(address))
                //打印请求、回复，可能影响性能
                .DisableDirectStreaming()
                .OnRequestCompleted(apiCallDetails =>
                {
                    if (apiCallDetails.Success)
                    {
#if DEBUG
                        string infos = GetInfosFromApiCallDetails(apiCallDetails);
                        Console.WriteLine(infos);
#endif
                    }
                    else
                    {
                        string infos = GetInfosFromApiCallDetails(apiCallDetails);
                        Console.WriteLine(infos);
                    }
                }));

private string GetInfosFromApiCallDetails(IApiCallDetails r)
{
    string infos = "";
    infos += $"Uri:\n{r.Uri}\n";
    infos += $"Success:\n{r.Success}\n";
    infos += $"SuccessOrKnownError:\n{r.SuccessOrKnownError}\n";
    infos += $"HttpMethod:\n{r.HttpMethod}\n";
    infos += $"HttpStatusCode:\n{r.HttpStatusCode}\n";
    infos += $"DebugInformation:\n{r.DebugInformation}\n";
    foreach (var deprecationWarning in r.DeprecationWarnings)
        infos += $"DeprecationWarnings:\n{deprecationWarning}\n";
    if (r.OriginalException != null)
    {
        infos += $"OriginalException.GetMessage:\n{r.OriginalException.Message}\n";
        infos += $"OriginalException.GetStackTrace:\n{r.OriginalException.Message}\n";
    }
    if (r.RequestBodyInBytes != null)
        infos += $"RequestBody:\n{Encoding.UTF8.GetString(r.RequestBodyInBytes)}\n";
    if (r.ResponseBodyInBytes != null)
        infos += $"ResponseBody:\n{Encoding.UTF8.GetString(r.ResponseBodyInBytes)}\n";
    infos += $"ResponseMimeType:\n{r.ResponseMimeType}\n";
    return infos;
}
```

根据[Get raw query from NEST client](https://stackoverflow.com/questions/28939022/get-raw-query-from-nest-client)，也可以直接序列化
```C#
var json = elasticClient.RequestResponseSerializer.SerializeToString(request);
```


#### 示例代码
[ElasticsearchService](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNetCore3.1/SchoolManagement.Application/Students/ElasticsearchService.cs)

#### 参考资料
[Get raw query from NEST client](https://stackoverflow.com/questions/28939022/get-raw-query-from-nest-client)