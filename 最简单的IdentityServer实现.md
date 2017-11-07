## 组成
IdentityServer:用于登录、身份认证与授权  
Api:提供获得授权后调用的各接口  
Client(客户端,控制台):访问IdentityServer授权，再访问Api接口  
本文以官方demo:https://github.com/IdentityServer/IdentityServer4.Samples/tree/release/Quickstarts/1_ClientCredentials  进行讲解     

## 流程
<img width="312" alt="1" src="https://user-images.githubusercontent.com/19277908/32472204-660fd57a-c39c-11e7-950b-5513de0aea7b.png">     

预设：IdentityServer配置各Api相关信息，Api配置IdentityServer相关信息   
1.Client访问IdentityServer   
2.IdentityServer验证用户信息并授权，返回给Client   
3.Client拿着令牌去访问Api    
4.Api确认令牌，并返回请求结果  

## IdentityServer
#### 1.引用IdentityServer4  
#### 2.定义Api资源  
添加一个Config.cs文件,在其中定义Api资源   
Api资源指上述的Api，可以有多个，在这里设置了，并且Api的配置与之匹配，IdentityServer才能识别那个Api    
eg.IdentityServer项目的Api资源池里面有一个名叫"api1"的Api资源，Api项目中设置ApiName为"api1"，则双方匹配   
```C#
public static IEnumerable<ApiResource> GetApiResources()
{
    return new List<ApiResource>
    {
        //参数是资源名称,资源显示名称
        new ApiResource("api1", "My API")
    };
}
```
#### 3.定义Client    
继续在Config.cs中添加Client     
Client指的是各个调用服务的客户端，可以有多个    
用户要设置ClientId，这是它的唯一标志，在Client列表里面，ClientId不能重复，ClientSecrets是用来验证用户的密码，AllowedScopes记录了它的权限范围      
注意：可以多个客户端共用一个ClientId，则对于IdentityServer来说，这些客户端都是一个"Client"。这个在你的客户端都具有相同的权限范围，或者说要求完全一样的时候，可以简化为这样。   
```C#
public static IEnumerable<Client> GetClients()
{
    return new List<Client>
    {
        new Client
        {
            ClientId = "client",

            AllowedGrantTypes = GrantTypes.ClientCredentials,

            // 用于验证的secret
            ClientSecrets =
            {
                new Secret("secret".Sha256())
            },

            // 允许的范围
            AllowedScopes = { "api1" }
        }
    };
}
```
#### 4.配置IdentityServer   
在services里面添加IdentityServer，并且将Api资源和Client集合放入内存，交给IdentityServer   
```C#
public void ConfigureServices(IServiceCollection services)
{
    //配置IdentityServer,包括把Api资源,Client集合,密钥保存在内存
    services.AddIdentityServer()
        //设置临时签名凭据
        .AddDeveloperSigningCredential()
        //从Config类里面读取刚刚定义的Api资源
        .AddInMemoryApiResources(Config.GetApiResources())
        //从Config类里面读取刚刚定义的Client集合
        .AddInMemoryClients(Config.GetClients());
}
```
#### 5.在属性中将IdentityServer项目的端口号设置为5000  
![1](https://user-images.githubusercontent.com/19277908/32248620-9187449e-be5c-11e7-8142-fb9e5111920f.png)  
#### 6.查看IdentityServer的相关信息   
通过这个网址查看:http://localhost:5000/.well-known/openid-configuration  
![2](https://user-images.githubusercontent.com/19277908/32248574-7472e5de-be5c-11e7-9f17-6b25a6b473ff.png)   
```json
{
  "issuer": "http://localhost:5000",
  "jwks_uri": "http://localhost:5000/.well-known/openid-configuration/jwks",
  "authorization_endpoint": "http://localhost:5000/connect/authorize",
  "token_endpoint": "http://localhost:5000/connect/token",
  "userinfo_endpoint": "http://localhost:5000/connect/userinfo",
  "end_session_endpoint": "http://localhost:5000/connect/endsession",
  "check_session_iframe": "http://localhost:5000/connect/checksession",
  "revocation_endpoint": "http://localhost:5000/connect/revocation",
  "introspection_endpoint": "http://localhost:5000/connect/introspect",
  "frontchannel_logout_supported": true,
  "frontchannel_logout_session_supported": true,
  "backchannel_logout_supported": true,
  "backchannel_logout_session_supported": true,
  "scopes_supported": [
    "api1",
    "offline_access"
  ],
  "claims_supported": [],
  "grant_types_supported": [
    "authorization_code",
    "client_credentials",
    "refresh_token",
    "implicit"
  ],
  "response_types_supported": [
    "code",
    "token",
    "id_token",
    "id_token token",
    "code id_token",
    "code token",
    "code id_token token"
  ],
  "response_modes_supported": [
    "form_post",
    "query",
    "fragment"
  ],
  "token_endpoint_auth_methods_supported": [
    "client_secret_basic",
    "client_secret_post"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ],
  "code_challenge_methods_supported": [
    "plain",
    "S256"
  ]
}
```
## Api
#### 1.创建一个ASP.NET Core Web API项目   
#### 2.引用IdentityServer4.AccessTokenValidation  
#### 3.定义一个Api接口   
用于测试授权  
如果你直接访问http://localhost:5001/identity ,你会得到一个401错误,因为调用这个接口需要凭证   
这里设置一个Api接口，路由是"identity"，跟传统的/controller/action访问路由不同，GET请求访问/identity即可   
```C#
[Route("identity")]
[Authorize]
public class IdentityController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return new JsonResult(from c in User.Claims select new { c.Type, c.Value });
    }
}
```
#### 4.配置Api   
services添加IdentityServerAuthentication，设置授权地址为IdentityServer的网址（这里保证了在用户访问到未授权的方法时，会自动跳转到IdentityServer的授权页面）   
注意保证Api的ApiName在IdentityServer的Api集合中   
```C#
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvcCore()
            //将认证服务添加到DI,配置"Bearer"作为默认方案
            .AddAuthorization()
            .AddJsonFormatters();

        services.AddAuthentication("Bearer")
            //将IdentityServer访问令牌验证处理程序添加到DI中以供身份验证服务使用
            .AddIdentityServerAuthentication(options =>
            {
                //用于授权的地址
                options.Authority = "http://localhost:5000";
                options.RequireHttpsMetadata = false;
                //该Api项目对应的IdentityServer的Api资源,与GetApiResources方法里面的Api名称对应
                options.ApiName = "api1";
            });
    }

    public void Configure(IApplicationBuilder app)
    {
        //将认证中间件添加到流水线中，以便在对主机的每次呼叫时自动执行认证
        app.UseAuthentication();

        app.UseMvc();
    }
}
```
#### 5.在属性中将Api项目的端口号设置为5001   
## Client
客户端控制台演示请求访问令牌，然后使用此令牌访问API   
#### 1.新建一个.net core的控制台程序   
#### 2.引用IdentityModel   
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