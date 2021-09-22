#### MySQL死锁问题定位
摘抄自[mysql死锁 DeadLock定位与解决](https://blog.csdn.net/h2604396739/article/details/86632031)   
报错内容    
```
Deadlock found when trying to get lock； try restarting transaction
```
查看产生死锁的具体语句     
```sql
show engine innodb status;
```
然后根据具体执行sql分析    
思路可以有以下几种：    
1.改互斥锁为共享锁；      
2.减小上锁范围，避开会产生两个sql语句交集结果的索引，强制使用其他索引查询；    
3.思路同2，删除2中提到的上锁范围较大的索引；    

#### 