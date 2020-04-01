需要给数据库写个`GetSequenceNextID`的存储过程       
为了保证在数据录入时，主键SMID没有赋值的情况下对SMID进行赋值     
如果在代码中对SMID进行赋值，则可以不写这个存储过程    

[参考资料](http://ask.supermap.com/62090)     