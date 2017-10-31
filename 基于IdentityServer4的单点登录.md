### 下载示例代码
下载地址：https://github.com/IdentityServer/IdentityServer4.Samples   
本文以IdentityServer4.Samples/Quickstarts/6_AspNetIdentity/的项目作为示例进行讲解    

### 基本结构讲解 
项目结构如下  
![1](https://user-images.githubusercontent.com/19277908/32213798-b1f62e0c-be57-11e7-9448-d33a24f9a4ec.png)  
下面分开来讲  
#### IdentityServer
1.引用IdentityServer4.AspNetIdentity  
2.配置服务  
```C#
public void ConfigureServices(IServiceCollection services)
{
    var builder = services.AddIdentityServer();
}
```
3.配置管道  
注意配置管道要写在路由的前面...  
```C#
public void Configure(IApplicationBuilder app)
{
    app.UseIdentityServer();
}
```
4.定义资源(Resource)  
资源分为身份资源(Identity resources)和API资源(API resources)  
(1)身份资源(Identity resources)  
身份资源是用户的用户名，姓名或电子邮件地址等数据。身份资源具有唯一的名称，可以为其分配任意声明类型。然后，这些声明将被包含在用户的身份令牌中。客户端将使用scope参数来请求访问身份资源。  
身份资源可以是IdentityServer自带的资源,也可以是自定义的资源。  
```C#
public static IEnumerable<IdentityResource> GetIdentityResources()
{
    //自定义身份资源
    var customProfile = new IdentityResource(
        name: "custom.profile",
        displayName: "Custom profile",
        claimTypes: new[] { "name", "email", "status" });

    return new List<IdentityResource>
    {
        //IdentityServer自带的资源
        new IdentityResources.OpenId(),
        new IdentityResources.Profile(),
        customProfile
    };
}
```
(2)API资源(API resources)  
API资源是客户端访问API获得的资源   
```C#
public static IEnumerable<ApiResource> GetApis()
{
    return new[]
    {
        // 具有单一范围的简单API（在这种情况下，范围名称与api名称相同）
        new ApiResource("api1", "Some API 1"),

        // 扩展版本，更多的设置选项
        new ApiResource
        {
            Name = "api2",

            // 用于内部校验的密码
            // ApiSecrets是用于内部校验的，API的名称(Name)和密码(ApiSecrets)可以用于认证
            ApiSecrets =
            {
                new Secret("secret".Sha256())
            },

            // 在访问令牌中包含以下内容（除了subject ID）
            // UserClaims表示用户声明
            UserClaims = { JwtClaimTypes.Name, JwtClaimTypes.Email },

            // 该API定义了两个范围
            Scopes =
            {
                new Scope()
                {
                    Name = "api2.full_access",
                    DisplayName = "Full access to API 2",
                },
                new Scope
                {
                    Name = "api2.read_only",
                    DisplayName = "Read only access to API 2"
                }
            }
        }
    };
}
```
5.定义客户端（Client）   
根据不同的客户端，需要不同的配置，一些是MVC客户端的配置   
```C#
var mvcClient = new Client
{
    ClientId = "mvc",
    ClientName = "MVC Client",
    ClientUri = "http://identityserver.io",

    AllowedGrantTypes = GrantTypes.Hybrid,
    AllowOfflineAccess = true,
    ClientSecrets = { new Secret("secret".Sha256()) },
    //这里配置客户端的网址，多个客户端则是多个网址
    RedirectUris =           { "http://localhost:21402/signin-oidc" },
    PostLogoutRedirectUris = { "http://localhost:21402/" },
    FrontChannelLogoutUri =  "http://localhost:21402/signout-oidc",

    //允许的范围
    AllowedScopes =
    {
        IdentityServerConstants.StandardScopes.OpenId,
        IdentityServerConstants.StandardScopes.Profile,
        IdentityServerConstants.StandardScopes.Email,

        "api1", "api2.read_only"
    },
};
```
其他配置请参阅：   
https://identityserver4.readthedocs.io/en/release/topics/clients.html  
6.把资源信息和客户端信息交给IdentityServer——重写配置   
```C#
services.AddIdentityServer()
    //读取客户端列表
    .AddInMemoryClients(Clients.Get())
    //读取身份资源列表
    .AddInMemoryIdentityResources(Resources.GetIdentityResources())
    //读取API资源列表
    .AddInMemoryApiResources(Resources.GetApiResources())
    //设置临时签名凭据
    .AddDeveloperSigningCredential()
    //添加测试用户
    .AddTestUsers(TestUsers.Users);

//把认证信息保存在cookie里面,并设置指定cookie的名字和过期时间等
services.AddAuthentication("MyCookie")
    .AddCookie("MyCookie", options =>
    {
        options.ExpireTimeSpan = ...;
    });
```
这里需要注意的是，以上的资源信息和客户端信息是存在内存中的，可以设置为读取数据库   
参阅：https://identityserver4.readthedocs.io/en/release/quickstarts/8_entity_framework.html   
至此IdentityServer完成     

#### Api
1.引用IdentityServer4.AccessTokenValidation   
2.配置：将Api与IdentityServer服务器挂钩   
```C#
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvcCore()
            .AddAuthorization()
            .AddJsonFormatters();

        services.AddAuthentication("Bearer")
            .AddIdentityServerAuthentication(options =>
            {
                //这里添加IdentityServer服务器的地址
                options.Authority = "http://localhost:5000";
                options.RequireHttpsMetadata = false;
                //这个Api资源的名称，注意与IdentityServer的Api资源对应
                options.ApiName = "api1";
            });
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseAuthentication();

        app.UseMvc();
    }
}
```
3.添加一个新的Controller,使用此控制器来测试授权要求，以及通过Api可视化声明身份。   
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

#### Client
以MvcClient项目为例  
1.引用IdentityModel  
2.配置  
```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();

    JwtSecurityTokenHandler.DefaultInboundClaimTypeMap.Clear();

    services.AddAuthentication(options =>
        {
            options.DefaultScheme = "Cookies";
            options.DefaultChallengeScheme = "oidc";
        })
        .AddCookie("Cookies")
        .AddOpenIdConnect("oidc", options =>
        {
            options.SignInScheme = "Cookies";
            //IdentityServer服务器
            options.Authority = "http://localhost:5000";
            options.RequireHttpsMetadata = false;
            //这个客户端的Id,Secret
            options.ClientId = "mvc";
            options.ClientSecret = "secret";
            options.ResponseType = "code id_token";

            options.SaveTokens = true;
            options.GetClaimsFromUserInfoEndpoint = true;
            //这个客户端的范围集合
            options.Scope.Add("api1");
            options.Scope.Add("offline_access");
        });
}

public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }

    app.UseAuthentication();

    app.UseStaticFiles();
    app.UseMvcWithDefaultRoute();
}
```
3.使用用户令牌访问Api   
```C#
var accessToken = await HttpContext.GetTokenAsync("access_token");

var client = new HttpClient();
client.SetBearerToken(accessToken);
//访问之前定义好的Api项目的方法
var content = await client.GetStringAsync("http://localhost:5001/identity");
```
4.使用application identity访问Api   
```C#
//先访问IdentityServer服务器，获得授权令牌
//传参访问地址、客户端Id，客户端Secret
var tokenClient = new TokenClient("http://localhost:5000/connect/token", "mvc", "secret");
//传参范围
var tokenResponse = await tokenClient.RequestClientCredentialsAsync("api1");

//根据授权令牌访问Api
var client = new HttpClient();
client.SetBearerToken(tokenResponse.AccessToken);
//访问之前定义好的Api项目的方法
var content = await client.GetStringAsync("http://localhost:5001/identity");
```
参考文档:    
https://identityserver4.readthedocs.io/en/release/topics/startup.html   

### 相关文档
其他本文没有涵盖的内容，可以去官网进行查看：    
https://identityserver4.readthedocs.io/en/release/index.html  