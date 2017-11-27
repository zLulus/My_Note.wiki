### 在AngularJs的controller里面进行格式化
```js
vm.firstTime = $filter('date')(data.data, "yyyy-MM-dd hh:mm:ss"); 
```
### 在html中进行格式化
```js
{{vm.secondTime | date:'yyyy-MM-dd hh:mm:ss'}}
```

示例代码：   
https://github.com/zLulus/NotePractice/blob/dev3/Website/NotePractice/Views/AngularjsStudy/TimeFormat.cshtml   
详细格式说明：   
http://www.jianshu.com/p/b25beea3d9ca  