首先安装npm-audit-html
```
npm i -g npm-audit-html
```
然后输出报告
```
npm audit --json | npm-audit-html
```
结果report.html会创建在根目录，打开后如图所示     
![QQ图片20220629220948](https://user-images.githubusercontent.com/19277908/176457769-c62161a1-bfd2-4a56-9cd2-534a636e5312.png)     

#### 注意事项
如果你使用的是淘宝或者华为镜像源，你将无法使用npm audit的功能，需要换回官方的源
```
npm config set registry https://registry.npmjs.org/
```

#### 参考资料
[npm-audit](https://docs.npmjs.com/cli/v6/commands/npm-audit)    
[Display npm audit vulnerabilities in html format](https://stackoverflow.com/questions/50569836/display-npm-audit-vulnerabilities-in-html-format)    