## 取消跳转链接功能，添加事件  注意字符串的处理
```js
href="JavaScript:void(0)"  取消跳转链接功能
```
## onclick添加方法
单引号包裹字符串变量，否则会认为是对象  or var name=@shop.Name; 再传参name
```js
<a href="javascript:void(0)" onclick="PostData(@shop.ID,'@shop.Name')">选择</a>
```
设置锚点，跳转本页XX位置
```js
href=”#XXX”   url+”#XXX”  跳转当前页码XXX位置（锚点）
```
链接：http://www.jb51.net/web/170879.html
1、  使用id定位
2、  使用name定位
3、  使用js定位
网址新打开窗口
```js
<a href="http://www.baidu.com"target="_Blank">百度</a>
```
_Blank是新窗口
_Self是自身
_Parent是父窗口
_Top是顶层窗口
常用：将图片包裹到a标签内部
```js
<a href="http://cn.bing.com/" target="_Blank"><img src="~/Images/cat1.png" alt="Cat"></a>
```