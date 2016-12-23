```js
var merchantStatusText= $(target).prev();    //jQuery方法
var merchantStatusText= target.previousSbiling;  //DOM属性
$(merchantStatusText).text("审核已通过");    //jQuery
$(merchantStatusText).css("color","#449D44");   //jQuery
$(target).hide();
```
target是DOM对象，要使用jQuery方法，必须用$()包装