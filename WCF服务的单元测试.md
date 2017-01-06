# WCF(SOAP)测试基本流程
### 创建单元测试项目
加图

### 引用WCF服务
加图

### 写测试方法
调用Client对象的方法     
测试方法应该把成功、失败、多种报错分情况进行测试，以保证业务逻辑的正确性       
正常执行，返回成功结果       
正常执行，返回失败结果      
异常执行，返回报错结果，如果有多种情况，则分情况写多个测试方法        
```C#
[TestClass]
public class UnitTest1
{
    //测试SOAP服务
    //1、添加服务引用
    //2、使用Client对象
    [TestMethod]
    public void IsGreaterThanZero_True()
    {
        //正常执行，返回成功结果
        SoapService.Service1Client client = new SoapService.Service1Client();
        bool result= client.IsGreaterThanZero(1);
    }

    [TestMethod]
    public void IsGreaterThanZero_False()
    {
        //正常执行，返回失败结果
        SoapService.Service1Client client = new SoapService.Service1Client();
        bool result = client.IsGreaterThanZero(0);
    }

    [TestMethod]
    public void IsGreaterThanZero_Fail()
    {
        //异常执行，返回报错结果  此方法由于过于简单，故而没有这种情况
    }
}
```

### 运行/调试
右键方法名，运行测试或者调试测试
加图
测试结果可以根据方法上面的图标确定，也可以查看测试详情
加图

# WCF(Rest)测试基本流程
### 创建单元测试项目

### 启动WCF服务
无论本地还是服务器的     
打开网页，确定WCF服务运行正常     
加图 

### 写测试方法
根据服务的配置，依照指定格式，访问目标网址    

### 运行/调试
