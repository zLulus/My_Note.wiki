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
身份资源可以是IdentityServer自带的资源,也可以是自定义的资源
```C#
public static IEnumerable<IdentityResource> GetIdentityResources()
{
    var customProfile = new IdentityResource(
        name: "custom.profile",
        displayName: "Custom profile",
        claimTypes: new[] { "name", "email", "status" });

    return new List<IdentityResource>
    {
        new IdentityResources.OpenId(),
        new IdentityResources.Profile(),
        customProfile
    };
}
```
#### Api

#### Client
以MvcClient为例

参考文档:
https://identityserver4.readthedocs.io/en/release/topics/startup.html

### 基于此示例的修改


### 相关文档
其他本文没有涵盖的内容，可以去官网进行查看：  
https://identityserver4.readthedocs.io/en/release/index.html  