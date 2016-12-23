## 比较
作用都是在View和Controller之间传值，是全局变量
ViewBag是dynamic，ViewData是字典
ViewBag比ViewData慢
ViewBag在ViewPage中查询数据时不需要类型转换，ViewData在ViewPage中查询数据时需要转换合适的类型
 
## 使用
ViewData
```js
<h1>@ViewData["Title"]</h1>
```
```C#
ViewData["Title"] = " UsingViewData";
```
 
ViewBag
```js
<h1>@ViewBag.Title</h1>
```
```C#
ViewBag.Title = " Using ViewBag";
```