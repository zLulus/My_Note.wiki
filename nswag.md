#### 作用
根据api自动生成前端服务

#### 目录
/nswag
有三个文件
```
refresh.bat
service.config.nswag
service.extensions.ts
```

#### 使用
1.启动服务
2.配置service.config.nswag
```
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

5.在service-proxy.module.ts中添加新的服务

6.在Component中注入、使用
```
import { Component, OnInit } from '@angular/core';
import { XXXServiceProxy } from '@shared/service-proxies/service-proxies';

@Component({
  selector: 'app-xxx-xxx',
  templateUrl: './xxx-xxx.component.html',
  styles: []
})
export class XXXComponent implements OnInit {

  constructor(
    private _xxxService: XXXServiceProxy
  ) { }

  ngOnInit() {
    this._xxxService.getxxx();
  }

}
```
