# My97DatePicker  
http://jingyan.baidu.com/article/e6c8503c7244bae54f1a18c7.html
```js
<input type="text" name="start"id="startDate"class="form-controlWdate"onFocus="WdatePicker({dateFmt:'yyyy-MM-dd'})"style="display:inline;width:150px"/>
```
## 设置控件初始时间：当天
```js
$("#start").val(newDate().getFullYear() +"-" + (new Date().getMonth() + 1) +"-" + new Date().getDate());
date.getMonth()+1   +1不能少，否则是上个月
date.getFullYear()
```
## Datepicker
http://www.runoob.com/jqueryui/example-datepicker.html