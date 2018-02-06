为了强制更新文件，取消浏览器缓存    
```html
<link rel="stylesheet" href="~/XXX.css?time='+new Date().getTime()+'">
<script src="~/XXX.js?time='+new Date().getTime()+'"></script>
```

#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetFramework/NotePractice/Views/AddTimeStamp

#### Tips
使用时间戳，每次请求都会更新文件，用户体验不佳      
更好的方式是使用hash，webpack对js和sass进行编译生成，文件名-[hash].js    