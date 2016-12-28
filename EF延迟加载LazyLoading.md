# 优点
只在需要的时候加载数据，不需要预先计划，避免了各种复杂的外连接、索引、视图操作带来的低效率问题

# 缺陷：多次与DB交互，性能降低
阻止延迟加载解决方案：
1、ToList()，返回的东西是个内存级的对象，就是说强迫它在这里执行了一次SQL语句，查询到的东西被放在Web服务器内存里了，这样可以达到缓存的效果，这就阻止了延迟加载
2、在构造函数等地方写
```C#
ContextOptions.LazyLoadingEnabled = false;
```
3、去掉属性里的virtual

# 使用方式：两步
第一：在需要延迟加载的属性前加上virtual ,该属性的类型可以是任务的集合类型ICOLLOCT<T>或者是0/1..1关联属性。
如： 
```C#
public virtual List<Product> Products { get; set; }
```

第二：在context构造器中开启延迟加载功能
```C#
ContextOptions.LazyLoadingEnabled = true;
```
![1](https://cloud.githubusercontent.com/assets/19277908/21515752/579525bc-cd0d-11e6-97f7-a24672816f5a.png)

# 现象
会在对象中产生私有字段
![1](https://cloud.githubusercontent.com/assets/19277908/21515580/08b6c9ba-cd0c-11e6-84df-0fe428df5733.png)

# 其他
贪婪加载/显示加载     http://www.cnblogs.com/wlflovenet/archive/2011/07/29/EFandMvc6.html