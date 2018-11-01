## ajax异步
通过ajax去请求数据，然后在js里面得到返回结果，赋值location.href
```

```

## form同步
通过post form表单提交数据，然后在表单对应的Action里面调用Redirect
```

```

#### 注意
二者不可混用，比如ajax请求+Redirect，这样返回的页面在Network请求里面，而不是实现跳转页面