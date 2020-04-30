NULL这个值表示`UNKNOWN(未知)`:它不表示“”(`空字符串`)    

使用`IS NULL`、`IS NOT NULL`操作符    
总数据   
![TIM图片20200430161410](https://user-images.githubusercontent.com/19277908/80688209-08ab6d00-8afe-11ea-9e09-44ae1640e850.png)   

#### IS NULL
```sql
select * from Test2 where VERSION is null
```   
结果   
![TIM图片20200430161542](https://user-images.githubusercontent.com/19277908/80688237-13fe9880-8afe-11ea-840d-5e8e0aad5e0e.png)   

#### IS NOT NULL
```sql
select * from Test2 where VERSION is not null
```
结果   
![TIM图片20200430161713](https://user-images.githubusercontent.com/19277908/80688262-1e209700-8afe-11ea-9c6d-3f74e679e7b4.png)   

#### =
```sql
select * from Test2 where VERSION =''
```
结果   
![TIM图片20200430161647](https://user-images.githubusercontent.com/19277908/80688291-2678d200-8afe-11ea-9053-e35d42554a98.png)   

#### !=
```sql
select * from Test2 where VERSION !=''
```
结果   
![TIM图片20200430161713](https://user-images.githubusercontent.com/19277908/80688360-3db7bf80-8afe-11ea-93dd-a7f4d8a3baed.png)   

#### 其他
```sql
select * from Test2 where VERSION !=null
select * from Test2 where VERSION =null
```
查询结果为空    

#### 参考资料
[SQL 中的 NULL 你真的懂了吗？【数据库｜SQL】](https://blog.csdn.net/lnotime/article/details/104847946)    
[SQL NULL 值](https://www.runoob.com/sql/sql-null-values.html)
