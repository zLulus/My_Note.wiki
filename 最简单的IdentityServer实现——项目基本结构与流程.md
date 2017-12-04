## 项目结构
共分为三个组成部分：   
1. IdentityServer:用于登录、身份认证与授权  
2. Api:提供获得授权后调用的各接口  
3. Client(客户端,控制台):访问IdentityServer授权，再访问Api接口  
本文以官方demo:https://github.com/IdentityServer/IdentityServer4.Samples/tree/release/Quickstarts/1_ClientCredentials  进行讲解     

## 流程
<img width="312" alt="1" src="https://user-images.githubusercontent.com/19277908/32472204-660fd57a-c39c-11e7-950b-5513de0aea7b.png">     

预设：IdentityServer配置各Api相关信息，Api配置IdentityServer相关信息   
1.Client访问IdentityServer   
2.IdentityServer验证用户信息并授权，返回给Client   
3.Client拿着令牌去访问Api    
4.Api确认令牌，并返回请求结果  

## 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/IdentityServer/IdentityServer.EasyDemo   