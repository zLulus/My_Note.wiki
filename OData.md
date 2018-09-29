开放数据协议 (OData) 是一种用于 web 的数据访问协议     
OData 提供统一的方式来查询和操作数据集通过 CRUD 操作 （创建、 读取、 更新和删除）  
以下以asp .net为例作讲解    
## Server:向已存在的asp .net 项目中添加web api    
引用
```
Microsoft.AspNet.WebApi
Microsoft.AspNet.WebApi.Client
Microsoft.AspNet.WebApi.Cors
Microsoft.AspNet.WebApi.WebHost
```
在App_Start中添加类文件WebApiConfig.cs
```C#
public class WebApiConfig
{
    public static void Register(HttpConfiguration configuration)
    {
        configuration.Routes.MapHttpRoute("API Default", "api/{controller}/{id}",
            new { id = RouteParameter.Optional });
    }
}
```
修改Global.asax.cs文件，注入WebApiConfig
```C#
//在注册默认路由之前 before registering the default Web Application route as that would otherwise take precedence.
WebApiConfig.Register(GlobalConfiguration.Configuration);
RouteConfig.RegisterRoutes(RouteTable.Routes);
```
#### 参考资料
https://stackoverflow.com/questions/11990036/how-to-add-web-api-to-an-existing-asp-net-mvc-4-web-application-project

## OData定义web api
分Server和Client两部分   
#### Server
配置  
```C#
ODataModelBuilder builder = new ODataConventionModelBuilder();
//多个实体，不能重名
builder.EntitySet<Product>("Products");
builder.EntitySet<Supplier>("Suppliers");
//定义自定义方法
builder.Function("GetSalesTaxRate")
        .Returns<double>()
        .Parameter<int>("PostalCode");
configuration.MapODataServiceRoute(
    routeName: "ODataRoute",
    routePrefix: null,
    model: builder.GetEdmModel());
```
实现相关接口   
完成之后，运行or发布Server，保证能够访问   
#### Client 
新建控制台（任意客户端）   
安装工具（需要重启VS）   
![1](https://user-images.githubusercontent.com/19277908/46242289-92aec380-c3f9-11e8-9fbf-dc5a31ce3c5d.png)   
新建服务代理   
![2](https://user-images.githubusercontent.com/19277908/46242290-92aec380-c3f9-11e8-9702-3eed3cebb36f.png)   
![3](https://user-images.githubusercontent.com/19277908/46242291-92aec380-c3f9-11e8-9ded-62377a2ff0a6.png)   
配置服务代理：打开.tt文件，如图所示，有一个MetadataDocumentUri参数，配置为Server的网址，保存之后，会自动生成服务代理（更新也是这个步骤）   
![4](https://user-images.githubusercontent.com/19277908/46242298-a22e0c80-c3f9-11e8-89e0-8ba05a4fd24b.png)   
调用服务   
```C#
string serviceUri = "http://localhost:5003/";
var container = new Default.Container(new Uri(serviceUri));
//调用自定义方法
var rate = container.GetSalesTaxRate(1);
```
#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetFramework/NotePractice   
https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetFramework/OData.Client     
#### 参考资料
https://docs.microsoft.com/zh-cn/aspnet/web-api/overview/odata-support-in-aspnet-web-api/odata-v4/create-an-odata-v4-endpoint     
https://docs.microsoft.com/zh-cn/aspnet/web-api/overview/odata-support-in-aspnet-web-api/odata-v4/create-an-odata-v4-client-app      
http://www.cnblogs.com/bluedoctor/p/4384659.html      