String类型直接继承自Object。       
直接继承自Object的类型一定是引用类型，因为所有的值类型都继承自System.ValueType（System.ValueType却是一个引用类型）。    
string是引用类型，但是其又具有值类型的一些特性。   
string字符串之间的比较，比较的是“值”，而不是“引用地址”。(MS重写了==运算符所致)       
String被分配在堆上，而不是栈上。    

#### 参考资料
[C# string特殊引用类型](https://yq.aliyun.com/articles/414283)    
[C#中特殊的引用类型string不同方面](https://blog.csdn.net/liangjiabao5555/article/details/86559304)

