要求
```
.net core 2.1
```
引用包
```
Microsoft.AspNetCore.SpaServices
```
关键代码
```C#
services.AddSpaStaticFiles(c =>
{
    c.RootPath = "ClientApp/dist";
});
```
```C#
app.UseSpa(spa =>
{
    // To learn more about options for serving an Angular SPA from ASP.NET Core,
    // see https://go.microsoft.com/fwlink/?linkid=864501

    spa.Options.SourcePath = "ClientApp";

    if (env.IsDevelopment())
    {
        spa.UseAngularCliServer(npmScript: "start");
    }
});
```

#### 参考资料
http://www.talkingdotnet.com/implement-asp-net-core-spa-template-feature-in-angular6-app/    
https://docs.microsoft.com/zh-cn/aspnet/core/client-side/spa/angular?view=aspnetcore-2.1&tabs=visual-studio    