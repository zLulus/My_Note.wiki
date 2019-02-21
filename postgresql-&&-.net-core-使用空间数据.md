#### 建表
```C#
public class City
{
    [Key]
    public long Id { get; set; }
    public string CityName { get; set; }
    public Point Location { get; set; }
}
```
#### 迁库的时候报错
```
could not open extension control file ".../PostgreSQL/version/share/extension/postgis.control": No such file or directory
```
下载[postgis](https://postgis.net/install/)，并安装，解决这个问题   
报错
```
could not load library ".../postgis-2.5.dll": %1 is not a valid Win32 application.
```
参考资料    
https://blog.csdn.net/xinshijimanon/article/details/80521947         
#### 增删改查
```C#

```
#### 计算
```C#

```

#### 示例代码


#### 参考资料
https://www.npgsql.org/efcore/mapping/nts.html