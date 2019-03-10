#### 安装nrm
```
npm install -g nrm
```

#### 查询源
注意前面带*的是当前使用的源
```
nrm ls
```
#### 添加源
```
nrm add <registry> <url>
eg.
nrm add test http://xxxx/repository/npm-public/
```
#### 切换源
```
nrm use <registry>
eg.
nrm use taobao
```
#### 删除源
```
nrm del <registry>
eg.
nrm del test
```
#### 测试速度
```
nrm test
```
#### 如果有私有源，建议操作    
```
先在package.json干掉特定源xxx
then用npm源 npm i (此时使用官方源)
then nrm use换私有源 npm i xxx --save
finally 换回官方源
```

#### 安装与卸载     
```
npm i
npm uninstall
```
#### 参考资料
https://blog.csdn.net/anway12138/article/details/79455224