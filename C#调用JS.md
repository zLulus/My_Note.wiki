#### C#调用JS库
1.
https://github.com/sebastienros/jint      
可用，但是没有JS的环境     
https://github.com/sebastienros/jint/issues/240   
```C#
string filePath="";
string data="";
string jsCode = System.IO.File.ReadAllText(filePath);
var square = new Engine()
                                        .SetValue("data", data) // define a new variable
                                        .Execute(jsCode) // execute a statement
                                        .GetCompletionValue() // get the latest statement completion value
                                        .ToObject(); // converts the value to .NET
```
2.Microsoft.JScript
https://msdn.microsoft.com/zh-cn/library/microsoft.jscript.aspx?f=255&MSPPError=-2147217396

#### cmd调用node
http://phantomjs.org/quick-start.html   
phantomjs和js(含jquery)同目录    
cmd执行     
```
phantomjs和js XX.js 参数参数
```
获得结果

#### 比较绕的一种方式
控制台http请求网页->网页调用js->得到结果js对象->结果返回给控制台(即时通讯)    

#### 比较麻烦的一种方式
JS翻译成C#……是的，翻译=.=     