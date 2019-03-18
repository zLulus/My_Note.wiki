abp在后端抛出异常
```C#
throw new UserFriendlyException($"抛出一个错误");
```
在发布之前，需要设置是否把报错发送给前端    
如果将此设置为true，则会在出错时将所有异常和详细信息直接发送给客户端。 默认值：false（ABP隐藏来自客户端的异常详细信息，但特殊异常除外。）    
```C#
public override void PreInitialize()
{
    Configuration.Modules.AbpWebCommon().SendAllExceptionsToClients = false;
    #if DEBUG
    Configuration.Modules.AbpWebCommon().SendAllExceptionsToClients = true;
    #endif
}

```