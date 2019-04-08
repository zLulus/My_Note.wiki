#### 4种代码生成方法
Nswag提供4种代码生成方法
1、使用 NSwagStudio，这是一款 Windows 桌面应用，用于在 C# 和 TypeScript 中为 API 生成客户端代码。    
2、使用 NSwag.CodeGeneration.CSharp 或 NSwag.CodeGeneration.TypeScript NuGet 包在项目中执行代码生成。   
3、使用命令行中的 NSwag。    
4、使用 NSwag.MSBuild NuGet 包。   

这里仅讨论通过NSwagStudio，将swagger.json生成ts的接口，提供给前端使用    
并建立.bat文件，每次接口有更改的时候运行一次即可       
更多内容访问  [NSwag](https://github.com/RicoSuter/NSwag) 和  [NSwag 和 ASP.NET Core 入门](https://docs.microsoft.com/zh-cn/aspnet/core/tutorials/getting-started-with-nswag?view=aspnetcore-2.2&tabs=visual-studio)  

#### 下载并使用NSwagStudio
下载[NSwagStudio](https://github.com/RSuter/NSwag/wiki/NSwagStudio)    
NSwagStudio是独立软件，在菜单栏找到并打开     
如图所示，设置好swagger.json的网址，生成哪种代码以及其他相关内容   
图！！！！！！
Settings的最后一栏为输出目录     
运行`Generrate Outputs`预览，运行`Generrate Files`生成文件    

#### 设置refresh.bat
/nswag    
有三个文件    
```
refresh.bat
service.config.nswag
service.extensions.ts
```

#### 使用
1.启动swagger服务     
2.配置service.config.nswag     
```json
"swaggerGenerator": {
    "fromSwagger": {
        //这里
        "url": "http://localhost:2103/swagger/v1/swagger.json",
        "output": null
    }
},
```
3.启动bat文件refresh.bat    
4.查看前端源代码，已经生成ServiceProxy      
![1](https://user-images.githubusercontent.com/19277908/40772396-6e060c7a-64f2-11e8-90f1-8e15b94012af.png)    
5.在service-proxy.module.ts中添加新的服务     
![2](https://user-images.githubusercontent.com/19277908/40772397-6e5f7544-64f2-11e8-9dfa-2f7bcab8c82b.png)     
6.在Component中注入、使用    
```typescript
import { Component, OnInit } from '@angular/core';
import { AppComponentBase } from '@shared/component-base';
import { Injector } from '@angular/core';
import { XXXServiceProxy } from '@shared/service-proxies/service-proxies';

@Component({
  selector: 'app-personal-center',
  templateUrl: './XXX.component.html',
  styles: []
})

// AppComponentBase本地化
export class XXXComponent extends AppComponentBase implements OnInit {
  public settingsData: any = {};

  constructor(
    injector: Injector,
    private _XXXServiceProxy: XXXServiceProxy
  ) {
      super(injector);
  }

  ngOnInit() {
   this.settingsData = this._XXXServiceProxy.getXXX();
  }

}
```

#### 参考资料
[NSwag Tutorial: Generate an Angular TypeScript client from an existing ASP.NET Web API web assembly](https://blog.rsuter.com/nswag-tutorial-generate-an-angular-2-typescript-client-from-an-existing-asp-net-web-api-web-assembly/)   
[SwaggerToTypeScriptClientGenerator](https://github.com/RicoSuter/NSwag/wiki/SwaggerToTypeScriptClientGenerator)    
[SwaggerToTypeScriptClientGenerator Angular](https://github.com/RicoSuter/NSwag/wiki/SwaggerToTypeScriptClientGenerator-Angular)    
[Building Single Page Applications on ASP.NET Core 2.1 with Angular 6 – Part 3: Implementing Open API](http://www.codingflow.net/building-single-page-applications-on-asp-net-core-2-1-with-angular-6-part-3-implementing-open-api/)    
[.NetCore2.1 WebAPI 根据swagger.json自动生成客户端代码](https://www.cnblogs.com/hunanzp/p/9297361.html)  
[NSwagStudio](https://github.com/RicoSuter/NSwag/wiki/NSwagStudio)     
[Infrastructure Angular NSwag](https://docs.aspnetzero.com/documents/aspnet-core-angular/latest/Infrastructure-Angular-NSwag)   
[install相关内容](https://www.npmjs.com/package/nswag)    
[SwaggerToTypeScriptClientCommand](https://github.com/RicoSuter/NSwag/wiki/SwaggerToTypeScriptClientCommand)     