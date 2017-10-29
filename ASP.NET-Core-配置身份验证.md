以AspUser的Password为例,去掉最少1个大写字母,1个小写字母等等坑爹的要求   
在Startup的ConfigureServices中进行配置   
```C#
services.Configure<IdentityOptions>(options =>
{
    // Password settings
    //是否要求有数字
    options.Password.RequireDigit = false;
    //密码要求的最小长度
    options.Password.RequiredLength = 6;
    //是否要求有非字母数字的字符
    options.Password.RequireNonAlphanumeric = false;
    //是否要求有大写的ASCII字母
    options.Password.RequireUppercase = false;
    //是否要求有小写的ASCII字母
    options.Password.RequireLowercase = false;
    options.Password.RequiredUniqueChars = 6;
});
```

参考文档:(更全面)   
https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity?tabs=visual-studio%2Caspnetcore2x