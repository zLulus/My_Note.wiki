在 Blazor 中，`依赖注入（Dependency Injection, DI）`是一个重要的概念，它允许我们以`解耦`的方式将服务注入到组件中。   
以下是一个简单的 Blazor 依赖关系注入的代码例子。   

首先，我们定义一个简单服务接口的 `IDataService` 和一个实现该接口的 `DataService` 类：
```C#
public interface IDataService
{
    string GetData();
}

public class DataService : IDataService
{
    public string GetData()
    {
        return "Data from the service!";
    }
}
```

接下来，我们需要在 Blazor 应用的`启动类`中`注册`这个服务。在 `Blazor WebAssembly` 应用中，这通常在 `Program.cs` 文件中完成；在 `Blazor Server` 应用中，则在 `Startup.cs` 文件中完成。

对于 Blazor WebAssembly 应用：
```C#
// Program.cs  
builder.Services.AddSingleton<IDataService, DataService>();
```
对于 Blazor Server 应用：
```C#
// Startup.cs  
public void ConfigureServices(IServiceCollection services)  
{  
    services.AddSingleton<IDataService, DataService>();  
    // ... 其他服务注册 ...  
}
```

现在，服务已经被注册为`单例（AddSingleton）`，意味着在整个应用生命周期中只有一个实例。我们也可以使用 `AddScoped` 或 `AddTransient` 来注册具有不同`生命周期`的服务。

最后，在组件中使用 `[inject]` 属性来注入服务：
```razor
@page "/inject-service"
@using BlazorDemoApp.Services

@inject IDataService DataService

<h1>Inject Service</h1>
<p>@DataService.GetData()</p>

@code {
    // 可以在这里使用 DataService，因为它已经被注入到组件中了
}
```

在上面的组件中，我们使用了 `@inject` 指令来注入 `IDataService`。现在，我们可以在组件的代码中通过 `DataService` 属性来访问服务，并调用其方法。当组件被渲染时，Blazor 的依赖关系注入系统会处理服务的创建和注入。

注意：
在 Blazor WebAssembly 应用中，Program.cs 是应用的入口点，并且使用 WebAssemblyHostBuilder 来配置服务。
而在 Blazor Server 应用中，Startup.cs 类用于配置服务，并且使用 ASP.NET Core 的 IServiceCollection。这两个场景下的依赖关系注入配置方式略有不同，但核心概念是一致的。

#### 示例代码
