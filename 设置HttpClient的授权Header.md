使用HttpClient登陆成功后，客户端会自动携带 cookie（同一HttpClient） ，不需要再手动添加    
手动添加授权Header     
```
httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", "Your Oauth token");
```

#### 参考资料
[Setting Authorization Header of HttpClient](https://stackoverflow.com/questions/14627399/setting-authorization-header-of-httpclient)    
[C# HttpClient 请求认证、数据传输笔记](https://www.cnblogs.com/whuanle/p/11656734.html)