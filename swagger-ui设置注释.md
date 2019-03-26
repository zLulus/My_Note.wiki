接口项目，右键属性，勾选生成xml文件   
设置xml文件路径      
```C#
options.IncludeXmlComments(xmlFilePath);
```

以ABP for .net core项目举例
.Application项目勾选生成xml文件     
![1](https://user-images.githubusercontent.com/19277908/54965580-1a8e1880-4fac-11e9-9c42-a83a4ec483f9.png)    
在Startup.cs中配置xml文件     
```
public class Startup
{
    public IServiceProvider ConfigureServices(IServiceCollection services)
    {
	services.AddSwaggerGen(options =>
	{
		//......
		//设置xml注释文件
		var baseDirectory = System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().CodeBase); ;
		var xmlFileName = "\\" + typeof(EMMSApplicationModule).Assembly.GetName().Name +
							   ".XML";
		var xmlFilePath = $"{baseDirectory}{xmlFileName}";
		options.IncludeXmlComments(xmlFilePath);
		options.DocInclusionPredicate((docName, description) => true);
		//......
	});
    }
}
```

#### 参考资料
[webapi文档描述-swagger](https://www.cnblogs.com/yanweidie/p/5709113.html)