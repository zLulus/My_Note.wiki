#### 作用
根据api自动生成abp前端服务     
每次接口有更改的时候运行一次即可      
[NSwag github link](https://github.com/RicoSuter/NSwag)     

#### 目录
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
