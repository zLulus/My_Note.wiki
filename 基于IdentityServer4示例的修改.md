## 自己的业务与需要修改的内容
1.Client，Api Resource，Identity Resource从内存存储改为EF存储  
2.将一个Client改为多个Client  
3.将邮箱账号改为手机号账号  
4.Api需要增加一个查询用户信息的接口，提供给Client 

## 具体实施
#### Client，Api Resource，Identity Resource从内存存储改为EF存储
在IdentityServer项目的Startup.cs中进行数据库配置
```C#
public void ConfigureServices(IServiceCollection services)
{
	const string connectionString = @"数据库连接字符串";
	var migrationsAssembly = typeof(Startup).GetTypeInfo().Assembly.GetName().Name;

	services.AddIdentityServer()
		.AddDeveloperSigningCredential()
		.AddTestUsers(Config.GetUsers())
		//从数据库中添加配置数据 (clients, resources)
		.AddConfigurationStore(options =>
		{
			options.ConfigureDbContext = builder =>
				builder.UseSqlServer(connectionString,
					sql => sql.MigrationsAssembly(migrationsAssembly));
		})
		//从数据库中添加操作数据 (codes, tokens, consents)
		.AddOperationalStore(options =>
		{
			options.ConfigureDbContext = builder =>
				builder.UseSqlServer(connectionString,
					sql => sql.MigrationsAssembly(migrationsAssembly));

			// this enables automatic token cleanup. this is optional.
			options.EnableTokenCleanup = true;
			options.TokenCleanupInterval = 30;
		});
}
```
#### 将一个Client改为多个Client
不同的Client，配置的时候，ClientId不同   
其对应的ClientSecret,Scope也不同   
注意：   
在客户端的授权功能要求一致的情况下，也可以多个客户端使用同一个ClientId，比如单点登录，所有客户端要做的都是登录    
则在IdentityServer眼中，认为两个客户端是相同的，不过不影响业务流程（登录）  
#### 将邮箱账号改为手机号账号
将前端校验和数据库数据结构约束改为手机号即可
#### Api需要增加一个查询用户信息的接口，提供给Client  
