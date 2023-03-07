在日常开发中，我们经常会遇到需要传参和返回枚举值，默认情况下我们使用数值，需要双方约定好各种数值代表什么。这样的表示并不明确，无法见名知意。所以我们有没有办法让传参变成字符串，并且我们还能正确转换成枚举值呢？答案是可以。    
用原生的`JsonStringEnumConverter`或者`Newtonsoft.Json`的`StringEnumConverter`都可以实现。   
以下使用原生的`JsonStringEnumConverter`说明，只需要在`Program.cs`添加如下配置即可。    
```C#
builder.Services.AddControllers()
    .AddJsonOptions(options => { options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()); });
```
根据[JsonStringEnumConverter 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.text.json.serialization.jsonstringenumconverter?view=net-7.0&WT.mc_id=DT-MVP-5003010)的说明，`JsonStringEnumConverter`可以将枚举值转换为字符串以及从字符串转换为枚举值，并且支持自定义属性名称和值。     
如果想使用`Newtonsoft.Json`，可以参考[JsonConverter Attribute in ASP.NET Core 3.0 Web API](https://www.codeproject.com/Tips/5249190/JsonConverter-Attribute-in-ASP-NET-Core-3-0-Web-AP)。    

接下来写两个接口用于测试
```C#
[HttpGet(nameof(GetEnum))]
public ActionResult<TeacherDto> GetEnum()
{
    return Ok(new TeacherDto()
    {
        Id = Guid.NewGuid().ToString(),
        Age = 23,
        Name = "teacher 1",
        TeacherLevel = TeacherLevel.Assistant
    });
}

[HttpPost(nameof(PostEnum))]
public IActionResult PostEnum([FromBody] TeacherDto teacherDto)
{
    return Ok($"The value of TeacherLevel is {teacherDto.TeacherLevel}");
}
```
效果如下
![1](https://user-images.githubusercontent.com/19277908/223438649-2dde38ea-e6d8-4a36-bd98-224cb14fbe03.png)
![2](https://user-images.githubusercontent.com/19277908/223438681-74ee2e40-c640-43e2-bb0c-5787c5e1eaca.png)

#### 示例代码
[Program](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNet6/DotNet6WebAPI/DotNet6WebAPI/Program.cs)
[EnumTestController](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNet6/DotNet6WebAPI/DotNet6WebAPI/Controllers/EnumTestController.cs)
[TeacherLevel](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNet6/DotNet6WebAPI/DotNet6WebAPI.Domain/Enums/TeacherLevel.cs)

#### 参考资料
[JsonConverter Attribute in ASP.NET Core 3.0 Web API](https://www.codeproject.com/Tips/5249190/JsonConverter-Attribute-in-ASP-NET-Core-3-0-Web-AP)   
[JavaScriptSerializer - JSON serialization of enum as string](https://stackoverflow.com/questions/2441290/javascriptserializer-json-serialization-of-enum-as-string)](https://stackoverflow.com/questions/2441290/javascriptserializer-json-serialization-of-enum-as-string)    