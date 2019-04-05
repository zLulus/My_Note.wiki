定义一个数组
```ts
tags:any[];
```
方法1:filter   
删除并不留空位     
```ts
this.tags = this.tags.filter(tag => tag !== removedTag);
```
方法2:splice   
删除并不留空位     
```ts
const index = this.tags.indexOf(removedTag, 0);
if (index > -1) {
    this.tags.splice(index, 1);
}
```
方法3:remove    
删除并留空位，会有empty占位    
```ts
const index = this.tags.indexOf(removedTag, 0);
if (index > -1) {
    delete this.tags[index];
}
```

#### 示例代码
[示例代码](https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetCore/CoreNgAlain/src/app/routes/array-remove)

#### 参考资料
[How do I remove an array item in TypeScript?](https://stackoverflow.com/questions/15292278/how-do-i-remove-an-array-item-in-typescript)    
[Deleting array elements in JavaScript - delete vs splice](https://stackoverflow.com/questions/500606/deleting-array-elements-in-javascript-delete-vs-splice)