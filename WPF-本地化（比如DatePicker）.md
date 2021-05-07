在启动的时候设置：（比如App的`OnStartup`方法）
```C#
//设置为中文
CultureInfo culture = new System.Globalization.CultureInfo("zh-cn");
System.Threading.Thread.CurrentThread.CurrentCulture = culture;
System.Threading.Thread.CurrentThread.CurrentUICulture = culture;
```

#### 参考资料
[Localization in WPF DatePicker (SfDatePicker)](https://help.syncfusion.com/wpf/datepicker/localization#:~:text=Localization%20in%20WPF%20DatePicker%20%28SfDatePicker%29%20Localization%20is%20the,value%20to%20the%20resource%20string%20based%20on%20Culture)   
[C# CultureInfo 类之各国语言所对应的的区域性名称](https://blog.csdn.net/lhy2199/article/details/7410694)     