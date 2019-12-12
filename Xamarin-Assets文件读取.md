在Assets文件夹中添加`nlog.config`文件，在属性中将Build Action设置为`AndroidAsset`     
```C#
var steam = Assets.Open("nlog.config");
var xmlReader = System.Xml.XmlReader.Create(steam);
NLog.LogManager.Configuration = new NLog.Config.XmlLoggingConfiguration(xmlReader, null);
```
[NLog在Xamarin Android中的配置](https://github.com/NLog/NLog/wiki/Explicit-NLog-configuration-loading)         