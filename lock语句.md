## 应用场景
lock 确保当一个线程位于代码的临界区时，另一个线程不进入临界区。如果其他线程试图进入锁定的代码，则它将一直等待（即被阻止），直到该对象被释放。    
lock语句根本使用的就是`Monitor.Enter`和`Monitor.Exit`，也就是说lock(this)时执行Monitor.Enter(this)，大括号结束时执行Monitor.Exit(this)。    
应用场景：经常会应用于防止多线程操作导致公用变量值出现不确定的异常，用于确保操作的安全性，比如抢购。         
锁等于“行为可以预期”，不锁等于“行为不可预期”。     

## 抢购举例
假设有商品库存为10，共有1000名顾客在几乎同一时间进行抢购。    
不加lock的写法：    
```C#
Parallel.For(0, customerCount, (i) =>
{
	TryToBuyGoods(customerCount);
});
```
加lock的写法：    
```C#
Parallel.For(0, customerCount, (i) =>
{
	lock (inStockLock)
	{
		TryToBuyGoods(customerCount);
	}
});
```
加Monitor的写法：    
```C#
Parallel.For(0, customerCount, (i) =>
{
	bool lockWasTaken = false;
	try
	{
		System.Threading.Monitor.Enter(inStockLock, ref lockWasTaken);
		TryToBuyGoods(customerCount);
	}
	finally
	{
		if (lockWasTaken)
			System.Threading.Monitor.Exit(inStockLock);
	}
});
```
结果如下：    
![1](https://user-images.githubusercontent.com/19277908/76388551-50651200-6361-11ea-8472-13121540b14d.png)    
![2](https://user-images.githubusercontent.com/19277908/76388560-53f89900-6361-11ea-8adf-87c78f1a8c66.png)   
![3](https://user-images.githubusercontent.com/19277908/76388566-565af300-6361-11ea-84ca-1cc36065450a.png)     
可以看出，这种情况不加lock是非常危险的事情。    

#### 示例代码
[UseLockDemo](https://github.com/zLulus/NotePractice/blob/dev3/Console/CodeLibraryForDotNetCore/UseLock/UseLockDemo.cs)    

#### 参考资料
[lock 语句（C# 参考）](https://docs.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/lock-statement?WT.mc_id=DT-MVP-5003010)     