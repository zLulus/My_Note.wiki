引用
```
Hellang.Middleware.ProblemDetails
```
注册服务
```C#
//add ProblemDetails
//为异常消息统一规范格式
//统一处理异常，为不同的异常设置不同的信息
builder.Services.AddProblemDetails(opts =>
{
    opts.IncludeExceptionDetails = (ctx, ex) =>
    {
        return false;
    };
    opts.Map<CustomException>((ex) =>
    {
        var pd = StatusCodeProblemDetails.Create(StatusCodes.Status403Forbidden);
        pd.Detail = ex.Message;
        return pd;
    });
    opts.Map<Exception>((ex) =>
    {
        var pd = StatusCodeProblemDetails.Create(StatusCodes.Status500InternalServerError);
        pd.Detail = ex.Message;
        return pd;
    });
});
```
设置测试Api
```C#
[ApiController]
[Route("[controller]")]
public class ExceptionTestController : ControllerBase
{
    [HttpGet(nameof(Return404))]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public IActionResult Return404()
    {
        return new NotFoundResult();
    }
}
```

#### 效果
![1](https://user-images.githubusercontent.com/19277908/222949556-88a6bfd0-de0b-4a35-ac49-774229606206.png)   
![2](https://user-images.githubusercontent.com/19277908/222949558-a1434fc2-446e-4958-a943-6ff90557702d.png)   

#### 其他
如果需要添加额外信息，可以使用`Extensions`字典
```C#
opts.Map<Exception>((ex) =>
{
    var pd = StatusCodeProblemDetails.Create(StatusCodes.Status500InternalServerError);
    pd.Detail = ex.Message;
    pd.Extensions.Add("key1", "value1");
    pd.Extensions.Add("key2", 2);
    return pd;
});
```

#### 示例代码
[Program.cs](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNet6/DotNet6WebAPI/DotNet6WebAPI/Program.cs)   
[ExceptionTestController.cs](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNet6/DotNet6WebAPI/DotNet6WebAPI/Controllers/ExceptionTestController.cs)    

#### 参考资料
[Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc7807)    
[ProblemDetails.cs](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Http.Abstractions/src/ProblemDetails/ProblemDetails.cs)   
[ProblemDetails 类](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.aspnetcore.mvc.problemdetails?view=aspnetcore-7.0&WT.mc_id=DT-MVP-5003010)
[Hellang.Middleware.ProblemDetails](https://github.com/khellang/Middleware)    