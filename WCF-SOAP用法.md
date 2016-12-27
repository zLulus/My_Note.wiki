# 基本思路
1、新建一个WCF服务库     
2、在客户端引用处右键，添加服务引用     
![](https://cloud.githubusercontent.com/assets/19277908/21501848/771ed1bc-cc86-11e6-9ac5-9f8fa1b353f2.png)     
点击发现，选择目标服务  
设置好命名空间      
![](https://cloud.githubusercontent.com/assets/19277908/21501915/ebd5fc38-cc86-11e6-85ea-49540b5a64ec.png)     
可以在高级一栏里面，设置详细信息     
![](https://cloud.githubusercontent.com/assets/19277908/21501892/b556c30e-cc86-11e6-801d-4f0d8c73b5de.png)     
点击确认，添加服务引用

3、在客户端自动生成XXXClient类，可以直接调用服务的方法
例子
服务器
```C#
[OperationContract]
string GetData(int value);

public string GetData(int value)
{
    return string.Format("You entered: {0}", value);
}
```
客户端
```C#
ServiceReference1.Service1Client client = new ServiceReference1.Service1Client();
string result= client.GetData(1);
```
4、在添加服务引用之后，服务有所更新（新增、删除、修改方法），更新服务引用即可    
当然也可以删去并重新引用服务     
![](https://cloud.githubusercontent.com/assets/19277908/21502017/ba6e7df4-cc87-11e6-92c1-a8e2e1c9ec57.png)