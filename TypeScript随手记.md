## 下载typescript
使用SSTap+v2ray    
```
npm i typescript -g
```

## 生成
可以使用cmd，或者程序包管理器控制台
采用相对路径如下
```
tsc .\相对路径\XX.ts
```

## 调试
TypeScript最后会生成对应js,so在开发环境中可以调试ts(因为source map)，但是生成为js之后不可再调试   
类比：    

|            |            | 
| ------------- |:-------------:|    
| TS      | C# |     
| source map      | pdb |     
| IL     | js      |       
