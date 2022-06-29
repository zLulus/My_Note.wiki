首先安装npm-audit-html
```
npm i -g npm-audit-html
```
然后输出报告
```
npm audit --json | npm-audit-html
```

#### 注意事项
如果你使用的是淘宝或者华为镜像源，你将无法使用npm audit的功能，需要换回官方的源
```
npm config set registry https://registry.npmjs.org/
```

#### 参考资料
[npm-audit](https://docs.npmjs.com/cli/v6/commands/npm-audit)    
[Display npm audit vulnerabilities in html format](https://stackoverflow.com/questions/50569836/display-npm-audit-vulnerabilities-in-html-format)    