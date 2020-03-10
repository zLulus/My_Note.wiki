## inner join(等值连接) 
默认join方式，如果不加修饰词
只返回两个表中联结字段相等的行

## left join(左连接) 
返回包括左表中的所有记录和右表中联结字段相等

## right join(右连接)
与左连接相反

## full join(全连接)
返回左表和右表中的所有行。当某行在另一个表中没有匹配行时，则另一个表的选择列表列包含空值。      
即左连接、右连接结果的合并   

## 非等连接
使用等值以外的条件来匹配左、右两个表中的行
```sql
select A.c1,B.c2 from A join B on A.c3 != B.c3;
```

## 举例说明
表Article和表ArticleComment分别表示“文章”和“文章评论”，ArticleComment有Article外键ArticleId。表设计为：
![](https://img2020.cnblogs.com/blog/942899/202003/942899-20200310200841824-418373921.png)   
![](https://img2020.cnblogs.com/blog/942899/202003/942899-20200310200854002-2118481285.png)    
表Article数据如下：
![](https://img2020.cnblogs.com/blog/942899/202003/942899-20200310200904667-696677751.png)
表ArticleComment数据如下：
![](https://img2020.cnblogs.com/blog/942899/202003/942899-20200310200914033-1488489185.png)
需要注意的是，严格来说，任意的ArticleComment都应该有外键ArticleId，这里为了说明join，没有严格要求，ArticleId可以为空。
#### inner join(等值连接) 
```sql
select Article.Id,Article.Name,ArticleComment.Id as 'ArticleCommentId',ArticleComment.[Content],ArticleComment.ArticleId 
from Article
join ArticleComment on Article.Id=ArticleComment.ArticleId
```
结果：

#### left join(左连接) 
```sql
select Article.Id,Article.Name,ArticleComment.Id as 'ArticleCommentId',ArticleComment.[Content],ArticleComment.ArticleId 
from Article
left join ArticleComment on Article.Id=ArticleComment.ArticleId
```
结果：

#### right join(右连接)
```sql
select Article.Id,Article.Name,ArticleComment.Id as 'ArticleCommentId',ArticleComment.[Content],ArticleComment.ArticleId 
from Article
right join ArticleComment on Article.Id=ArticleComment.ArticleId
```
结果：

#### full join(全连接)
```sql
select Article.Id,Article.Name,ArticleComment.Id as 'ArticleCommentId',ArticleComment.[Content],ArticleComment.ArticleId 
from Article
full join ArticleComment on Article.Id=ArticleComment.ArticleId
```
结果：

#### 非等连接
```sql
select Article.Id,Article.Name,ArticleComment.Id as 'ArticleCommentId',ArticleComment.[Content],ArticleComment.ArticleId 
from Article
join ArticleComment on Article.Id!=ArticleComment.ArticleId
```
结果：

## 技巧
[sql Left right join 多表 注意表的连接顺序](https://github.com/zLulus/My_Note/wiki/sql-Left-right-join-%E5%A4%9A%E8%A1%A8-%E6%B3%A8%E6%84%8F%E8%A1%A8%E7%9A%84%E8%BF%9E%E6%8E%A5%E9%A1%BA%E5%BA%8F)