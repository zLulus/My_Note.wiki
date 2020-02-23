摘抄自[C#进阶系列——AOP？AOP！](https://www.cnblogs.com/landeanfen/p/4782370.html)     

AOP（Aspect-Oriented Programming，面向切面的编程），它是可以通过预编译方式和运行期动态代理实现在不修改源代码的情况下给程序动态统一添加功能的一种技术。     
AOP是希望能够将通用需求功能从不相关的类当中分离出来，能够使得很多类共享一个行为，一旦发生变化，不必修改很多类，而只需要修改这个行为即可。    

AOP是通过给对象成员加`Attribute`（包含MVC的Filter）的方式来`处理一些通用的和业务逻辑无关的逻辑`。    

#### 参考资料
[Aspect-oriented programming](https://en.wikipedia.org/wiki/Aspect-oriented_programming)