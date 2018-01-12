## Nuget引用
```
CefSharp.Wpf
CefSharp.Common
cef.redist.x64
cef.redist.x86
```
直接搜索安装CefSharp.Wpf即可，因为CefSharp.Wpf依赖于其他三个包，所以会自动安装四个包

## 先更改设置
指定特定的平台，x64或者x86，默认是Any CPU
不进行配置的话，CefSharp是不支持Any CPU的

## WPF写法
```
xmlns:cefSharpWPF="clr-namespace:CefSharp.Wpf;assembly=CefSharp.Wpf"
<cefSharpWPF:ChromiumWebBrowser Address="http://led.yoyocms.com/led/v4/"></cefSharpWPF:ChromiumWebBrowser>
```

## Any CPU的支持
https://github.com/cefsharp/CefSharp/issues/1714

## 官方资料
https://www.codeproject.com/Articles/881315/Display-HTML-in-WPF-and-CefSharp-Tutorial-Part    
https://github.com/cefsharp/CefSharp/wiki/Quick-Start     
http://cefsharp.github.io/     