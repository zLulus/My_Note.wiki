session是通过sessionid和服务器端的缓存进行实现的    
用户登录网站，网站返回一个sessionid放到cookie中，用户下一次进来会自动带上这个sessionid    
网站通过sessionid获得当前用户信息
```
Tips:sessionid才会放到cookie，并不是session本身放到cookie中
```
#### 自己实现session策略
服务器缓存一个键值对，然后把key返回给前端，前端每次带回来，效果就是一样的了    
