## 安装
#### Node.js
下载并安装[Node.js](https://nodejs.org/en/)
#### Angular
执行命令
```cmd
npm install -g @angular/cli
```
参考资料：
[angular quickstart](https://angular.io/guide/quickstart)
#### TypeScript
```cmd
npm install -g typescript
```

## 更新
#### 更新Node.js
未测试以下命令行
```cmd
npm install -g n 
n latest
```
我的做法是，去官网下载后直接覆盖安装，后面发现有问题，PC直接不识别npm了   
所以在系统的程序管理中删除Node.js并删除相关文件夹，重新安装后正常     
#### 更新已安装的npm库
```cmd
npm update -g
```
参考资料：
[npm更新和nodejs更新](https://blog.csdn.net/cui_shuang_xi/article/details/72723282)
#### 更新TypeScript
也可以使用上面的"更新已安装的npm库"
```cmd
npm install -g typescript@latest
```
参考资料：
[How to update TypeScript to latest version with npm?](https://stackoverflow.com/questions/39677437/how-to-update-typescript-to-latest-version-with-npm)   
#### 更新Angular
下列命令行适用于angular项目     
```cmd
ng update @angular/cli @angular/core
```
下面是angular官方的更新指南     
[ng update](https://angular.io/cli/update)    
[Angular Update Guide](https://update.angular.io/)      

#### 查看版本
```cmd
--node.js版本
node -v
--angular版本
ng -version
--TypeScript版本
tsc -v
```