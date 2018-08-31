## cmd调用phantomjs
官方资料：http://phantomjs.org/quick-start.html   
#### 手动执行
从官方下载phantomjs.exe，拷贝它与要执行的js同目录    
打开cmd，输入命令行（参考官方资料的命令行）
```
phantomjs XX.js 参数1 参数2
```
获得结果
#### 使用C#执行
```C#
//注意：保证phantomjs.exe和js在生成目录下存在
string url = "传参";
//这里调用cmd.exe
Process pProcess = new Process();
//调用phantomjs.exe
pProcess.StartInfo.FileName = $"phantomjs.exe所在路径（可以是相对路径）";
pProcess.StartInfo.RedirectStandardOutput = true;
pProcess.StartInfo.UseShellExecute = false;
pProcess.EnableRaisingEvents = false;
//在phantomjs.exe里面执行的命令
pProcess.StartInfo.Arguments = $"Test2.js所在路径（可以是相对路径） {url}";
pProcess.Start();

char[] spliter = { '\r' };
StreamReader sReader = pProcess.StandardOutput;
string[] output = sReader.ReadToEnd().Split(spliter);

foreach (string s in output)
    Console.WriteLine(s);

pProcess.WaitForExit();

//取出计算结果
Console.WriteLine(output[0]);
pProcess.Close();
```
```js
function Test() {
    //创建phantomjs对象
    var system = require('system');
    //取出参数
    var data = system.args[1];
    console.log(Math.floor(data));
}

Test();
phantom.exit();
```
示例代码:https://github.com/zLulus/NotePractice/tree/dev3/Console/CodeLibrary/ExcuteJsByPhantomjs

## C#调用JS库
1.jint
https://github.com/sebastienros/jint      
可用，但是没有JS的环境     
https://github.com/sebastienros/jint/issues/240   
```C#
//引用：Jint
string filePath = $"{Environment.CurrentDirectory}//ExcuteJs//TestJs.js";
string data1 = "1";
string data2 = "2";
string jsCode = System.IO.File.ReadAllText(filePath);
var square = new Engine()
                .SetValue("data1", data1) // define a new variable
                .SetValue("data2", data2) // define a new variable
                .Execute(jsCode) // execute a statement
                .GetCompletionValue() // get the latest statement completion value
                .ToObject(); // converts the value to .NET
```
#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/Console/CodeLibrary/ExcuteJs     
2.Microsoft.JScript    
https://msdn.microsoft.com/zh-cn/library/microsoft.jscript.aspx?f=255&MSPPError=-2147217396     
3.使用CefSharp创造浏览器环境     
4.Microsoft.ClearScript(比较新，没有实验)        
https://github.com/Microsoft/ClearScript      

## 比较绕的一种方式
控制台http请求网页->网页调用js->得到结果js对象->结果返回给控制台(即时通讯:SignalR)    

## 比较麻烦的一种方式
JS翻译成C#……是的，翻译=.=     