```
IElasticClient ElasticClient = new ElasticClient(new ConnectionSettings(new Uri($"ElasticsearchEndPoint"))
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

private static string GetInfosFromApiCallDetails(IApiCallDetails r)
{
    string infos = "";
    infos += $"Uri:{r.Uri}\n";
    infos += $"Success:{r.Success}\n";
    infos += $"SuccessOrKnownError:{r.SuccessOrKnownError}\n";
    infos += $"HttpMethod:{r.HttpMethod}\n";
    infos += $"HttpStatusCode:{r.HttpStatusCode}\n";
    infos += $"DebugInformation:{r.DebugInformation}\n";
    foreach (var deprecationWarning in r.DeprecationWarnings)
        infos += $"DeprecationWarnings:{deprecationWarning}\n";
    if (r.OriginalException != null)
    {
        infos += $"OriginalException.GetMessage:{ExceptionHelper.GetMessage(r.OriginalException)}\n";
        infos += $"OriginalException.GetStackTrace:{ExceptionHelper.GetStackTrace(r.OriginalException)}\n";
    }
    if (r.RequestBodyInBytes != null)
        infos += $"RequestBody:{Encoding.UTF8.GetString(r.RequestBodyInBytes)}\n";
    if (r.ResponseBodyInBytes != null)
        infos += $"ResponseBody:{Encoding.UTF8.GetString(r.ResponseBodyInBytes)}\n";
    infos += $"ResponseMimeType:{r.ResponseMimeType}\n";
    return infos;
}
```