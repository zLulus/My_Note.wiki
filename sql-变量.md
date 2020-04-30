摘抄自[SQL高级知识——变量](https://zhuanlan.zhihu.com/p/64521059)

#### 变量的定义
SQL Server中的变量就是一个参数，可以对这个参数进行赋值。

#### 变量的分类
变量分为`局部变量`和`全局变量`，局部变量用`@`来标识，全局变量用`@@`来标识（常用的全局变量一般都是已经定义好的）

#### 声明变量
变量在使用前必须先`声明`才能够使用。

#### 申明局部变量语法
```sql
DECLARE @变量名 数据类型；
```
例如：
```sql
DECLARE @A INT；
```

#### 局部变量赋值
声明完了变量就可以给变量赋值了，变量赋值有两种方式SET 或 SELECT
语法
```sql
SET 变量名=值
SELECT 变量名1=值1,变量名2=值2
```
SET只能给一个变量赋值，SELECT 可以给多个变量赋值。
例如
```sql
SET @A=3

SELECT @A=字段名1，@B=字段名2 FROM TABLE
```

#### 变量常用场景
变量一般用作参数去给字段赋值，即将变量的值反过来赋值给字段。   
```sql
DECLARE @ID INT
DECLARE @NAME VARCHAR2(50)
DECLARE @ADDRESS VARCHAR2(50) 
--用SET方法给变量赋值 ， 此方法一次只能给一个变量赋值
SET @ID=1
--将部门ID为1的客户姓名和地址，赋值给@NAME和@ADDRESS变量 ，此方法能一次多个变量赋值
SELECT @NAME=姓名,@ADDRESS=地址 FROM Customers WHERE 客户ID=@ID
--查询变量里的结果
SELECT @NAME,@ADDRESS
```

#### 变量的优势
1、使用简便    
当一个查询里同一个字段需要修改的地方较多的时候，我们只需要修改这个字段对应的变量内容，那么所有的字段对应的值都会一起跟着修改。  
2、可以提高查询效率。  
当我们使用查询的使用，数据库在执行这个查询语句的时候，如果不使用变量来修改值，实际上是`两个查询`。   
例如：  
```sql
SELECT * FROM TEST WHERE Student='张三'
SELECT * FROM TEST WHERE Student='李四'
```
执行这两个查询，数据库会制定两个执行计划，而制定执行计划是需要消耗系统资源的。  
而如果我们改成：   
```sql
DECLARE @NAME VARCHAR(20)
SET @NAME='张三'
SELECT * FROM TEST WHERE Student=@NAME
```
当我们修改@NAME的值为'李四'的时候，数据库还是会使用之前的执行计划。这样就节省了时间。   

#### 全局变量
全局变量使用@@来表示，一般都是系统预定义的一些全局变量。常用的全局变量有
```sql
@@ERROR ——最后一个SQL错误的错误号

@@IDENTITY —–最后一次插入的标识值

@@LANGUAGE —–当前使用的语言的名称

@@MAX_CONNECTIONS – 可以创建的同时连接的最大数目

@@ROWCOUNT —-受上一个SQL语句影响的行数

@@SERVERNAME —-本地服务器的名称

@@TRANSCOUNT —–当前连接打开的事物数

@@VERSION —–SQL Server的版本信息
```
例如查询数据库的版本号
```sql
PRINT @@VERSION
```
查询本地服务器的名称
```sql
PRINT @@SERVERNAME
```