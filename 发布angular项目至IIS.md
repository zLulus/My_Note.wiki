目标是“把angular的生成文件变成静态文件来访问”   
保证通过路由可以访问到index.html    
故而一般会选择把angular build生成放置在wwwroot下（.net core）   
在.angular-cli.json中设置    
```
"outDir": "wwwroot"  //默认为"dist"
```