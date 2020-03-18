## 单独使用IFormattable
IFormattable接口帮助类型实现了多样式的格式化输出。IFormattable 的ToString方法接受一个代表格式的字符串参数，通过对这个参数的分析来进行格式化输出。    

## 使用IFormatProvider
IFormattable.ToString方法接受一个IFormatProvider类型的参数，以允许类型的使用者提供格式化的方法。     

#### 示例代码

#### 参考资料
[IFormattable 接口](https://docs.microsoft.com/zh-cn/dotnet/api/system.iformattable?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)   
[IFormatProvider 接口](https://docs.microsoft.com/zh-cn/dotnet/api/system.iformatprovider?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)     