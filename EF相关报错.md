# EF7无法找寻依赖问题解决方案
现象:          
使用EF7的过程中,任何"dnx . XXX"的都会报错,提示"cannot resolve dependencies for target framework XXX".            
原因:        
项目所在目录不正确,dnx无法根据相对路径寻找引用.         
解决方案:          
 cd .\src             
 cd .\{项目名称}             
跳到正确目录即可   

# 当IDENTITY_INSERT设置为OFF时，不能为表"XXX"中的标识列插入显示值
解法1：设置为On       
SET IDENTITY_INSERT Movie ON    //在此之后进行操作，设置一次即可（需要有影响行才生效）          
INSERT INTO Movie (ID, name,time) VALUES(135,'hh','2016-07-01')           
解法2：主键设置为自增长，不要设置值，则操作成功           

# 无法为具有固定名称“System.Data.SqlClient”的 ADO.NET 提供程序加载在应用程序配置文件中注册的实体框架提供程序类型         
WCF项目的Bin文件夹下缺少EntityFramework.SqlServer.dll这个程序集导致的      
参考：http://www.th7.cn/Program/net/201403/183513.shtml

# 模型已生成，但出现警告或错误
EF的模型生成是根据主键来的，设置主键解决
![1](https://cloud.githubusercontent.com/assets/19277908/21515662/ae5b1a56-cd0c-11e6-9e4d-5a50d7568ca4.png)    
参考：http://blog.csdn.net/error/444.html?from=http%3a%2f%2fblog.csdn.net%2fh1634966%2farticle%2fdetails%2f41517371

