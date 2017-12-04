客户端控制台演示请求访问令牌，然后使用此令牌访问API   
## 1.新建项目并添加引用
新建一个.net core的控制台程序IdentityServer.EasyDemo.Client 
![1](https://user-images.githubusercontent.com/19277908/33535839-1261b6a0-d8eb-11e7-8fc5-169cf9c01524.png)     
引用IdentityModel   
![2](https://user-images.githubusercontent.com/19277908/33535850-2d562fb8-d8eb-11e7-83b6-af86e72f1abc.png)
```C#
//从元数据中发现终结点,查找IdentityServer
var disco = await DiscoveryClient.GetAsync("http://localhost:5000");
if (disco.IsError)
{
    Console.WriteLine(disco.Error);
    return;
}

//向IdentityServer请求令牌
var tokenClient = new TokenClient(disco.TokenEndpoint, "client", "secret");
var tokenResponse = await tokenClient.RequestClientCredentialsAsync("api1");

if (tokenResponse.IsError)
{
    Console.WriteLine(tokenResponse.Error);
    return;
}

Console.WriteLine(tokenResponse.Json);

//访问Api
var client = new HttpClient();
//把令牌添加进请求
client.SetBearerToken(tokenResponse.AccessToken);

var response = await client.GetAsync("http://localhost:5001/identity");
if (!response.IsSuccessStatusCode)
{
    Console.WriteLine(response.StatusCode);
}
else
{
    var content = await response.Content.ReadAsStringAsync();
    Console.WriteLine(JArray.Parse(content));
}
```