根据[Generating HTTP API clients using Visual Studio Connected Services](https://devblogs.microsoft.com/dotnet/generating-http-api-clients-using-visual-studio-connected-services/?WT.mc_id=DT-MVP-5003010)，我们得知，我们可以通过Visual Studio连接API，进而自动生成对应的客户端代码。    

首先，我们启动一个本地服务`DotNet6WebAPI`。代码可以参考[这里](https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNet6/DotNet6WebAPI)。  
![1](https://user-images.githubusercontent.com/19277908/224960596-77cadc8d-b90e-49ec-ad74-45808b877647.png)       
这里我们获得了一个API地址：http://localhost:5137/swagger/index.html。
它的schema地址为http://localhost:5137/swagger/v1/swagger.json。这个地址是我们后面需要用到的地址。    

然后我们创建一个客户端项目`DotNet6WebAPI.Client`。   
通过Visual Studio创建一个客户端代码：   
右键项目，添加连接服务。   
![2](https://user-images.githubusercontent.com/19277908/224961935-fe992640-5523-4b14-a412-0721c5de5cda.png)   
点击加号添加连接服务。这里支持的服务有`OpenAPI`、`gPRC`和`WCF服务`。   
![3](https://user-images.githubusercontent.com/19277908/224961943-dd95aad8-1fac-4bb4-b0b7-304b4efeddf9.png)   
![4](https://user-images.githubusercontent.com/19277908/224961947-21a99abf-b2da-4eed-a3b6-3658104410bd.png)   
这里我们可以选择一个`swagger.json`文件，也可以输入一个可访问的在线swagger文档。    
![5](https://user-images.githubusercontent.com/19277908/224961950-4531dd3e-ca0e-4ba6-abee-10b22f01c918.png)   
生成成功。   
![6](https://user-images.githubusercontent.com/19277908/224961960-b963cc7a-e1e4-4579-85c6-814200b5ebc7.png)    
接着我们就可以正常使用它了：    
```C#
using TestClientNamespace;

HttpClient httpClient = new HttpClient();
TestClient client = new TestClient("http://localhost:5137/", httpClient);
var enums = await client.GetEnumAsync();
Console.WriteLine(enums);
```
这里我们访问`GetEnum`接口，只需要调用相应的`GetEnumAsync`方法即可。如果存在参数，则方法会列出参数列表。   
返回结果如下：  
![8](https://user-images.githubusercontent.com/19277908/224983549-efe93c36-5d98-4eaa-9b58-73a07d9c041c.png)     

当API发生更新时，我们也可以通过Visual Studio更新客户端代码。   
![7](https://user-images.githubusercontent.com/19277908/224979812-f4e83455-0654-4937-9438-e5ff76747e83.png)      

#### 补充说明
除了通过VS的UI进行设置，我们也可以编辑`.csproj`项目文件，进行更加详细的设置    
```xml
<OpenApiReference Include="OpenAPIs\openapi.v1.json" CodeGenerator="NSwagCSharp" Namespace="YourNamaspace" ClassName="{controller}Client">
  <SourceUri>https://localhost:5000/swagger/v1/swagger.json</SourceUri>
</OpenApiReference>
```
这里`Include`设置了json文件的位置；  
`CodeGenerator`设置生成C#的代码；    
`Namespace`设置命名空间；    
`ClassName`设置生成的客户端的名称，这里使用`{controller}Client`，则会根据服务端的对应Controller生成客户端Client；  
`SourceUri`设置检查更新json文件的路径。   
我们还可以添加设置输出文件的位置：   
```xml
<ApiDocs Include="OpenAPIs\openapi.v1.json" DocName="v1" CsharpClientOutDir="OpenAPIs\YourClient.g.v1.cs" ClientNamespace="YourNamaspace" />
```
`CsharpClientOutDir`可以指定输出文件位置及文件名。   
结合起来的设置如下：   
```xml
<ItemGroup>
  <OpenApiReference Include="OpenAPIs\openapi.v1.json" CodeGenerator="NSwagCSharp" Namespace="YourNamaspace" ClassName="{controller}Client">
    <SourceUri>https://localhost:5000/swagger/v1/swagger.json</SourceUri>
  </OpenApiReference>
</ItemGroup>

<ItemGroup>
  <ApiDocs Include="OpenAPIs\openapi.v1.json" DocName="v1" CsharpClientOutDir="OpenAPIs\YourClient.g.v1.cs" ClientNamespace="YourNamaspace" />
</ItemGroup>
```

#### 示例代码
[DotNet6WebAPI.Client](https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNet6/DotNet6WebAPI.Client)   
[DotNet6WebAPI](https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNet6/DotNet6WebAPI)   

#### 参考资料
[Generating HTTP API clients using Visual Studio Connected Services](https://devblogs.microsoft.com/dotnet/generating-http-api-clients-using-visual-studio-connected-services/?WT.mc_id=DT-MVP-5003010)   