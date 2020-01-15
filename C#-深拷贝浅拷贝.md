为对象创建副本的技术称为拷贝（也叫克隆）。   
我们将拷贝分为浅拷贝和深拷贝。      

## 浅拷贝　
将对象中的所有字段复制到新的对象（副本）中。
其中，值类型字段的值被复制到副本中后，在副本中的修改不会影响到源对象对应的值。
而引用类型的字段被复制到副本中的是`引用类型的引用`，而不是引用的对象，在副本中对引用类型的字段值做修改`会影响到源对象本身`。     
调用`MemberwiseClone`方法（属于Object）    
```C#
//
// Summary:
//     Creates a shallow copy of the current System.Object.
//
// Returns:
//     A shallow copy of the current System.Object.
protected object MemberwiseClone()
{
	throw null;
}
```

## 深拷贝　
同样，将对象中的所有字段复制到新的对象中。    
不过，无论是对象的值类型字段，还是引用类型字段，都会被重新创建并赋值，对于副本的修改，`不会影响到源对象本身`。        
使用时，必须为其实现`ICloneable`接口中提供的`Clone`方法          


## 参考资料
[C# 深拷贝浅拷贝](https://blog.csdn.net/mochounv/article/details/52575700)     
[C#中浅拷贝与深拷贝（复制）](https://blog.csdn.net/bigpudding24/article/details/48490145)     