可以使用Navicat/powershell来操作    

## Insert
#### insertMany()
```json
db.inventory.insertMany([
   // MongoDB adds the _id field with an ObjectId if _id is not present
   { item: "journal", qty: 25, status: "A",
       size: { h: 14, w: 21, uom: "cm" }, tags: [ "blank", "red" ] },
   { item: "notebook", qty: 50, status: "A",
       size: { h: 8.5, w: 11, uom: "in" }, tags: [ "red", "blank" ] },
   { item: "paper", qty: 100, status: "D",
       size: { h: 8.5, w: 11, uom: "in" }, tags: [ "red", "blank", "plain" ] },
   { item: "planner", qty: 75, status: "D",
       size: { h: 22.85, w: 30, uom: "cm" }, tags: [ "blank", "red" ] },
   { item: "postcard", qty: 45, status: "A",
       size: { h: 10, w: 15.25, uom: "cm" }, tags: [ "blue" ] }
]);
```
#### insertOne() 
```json
db.inventory.insertOne(
   { item: "book", qty: 25, status: "C",
       size: { h: 16, w: 20, uom: "cm" }, tags: [ "blank", "red" ] }
);
```

## Query
#### find()
```json
# 查询全部
db.inventory.find( {} )
# 查询status="D"的
db.inventory.find( { status: "D" } )
# 查询同时符合下面三种条件的(匹配嵌入式文档)
db.inventory.find( { size: { h: 14, w: 21, uom: "cm" } } )
# 匹配嵌入文档中的

## Update
在MongoDB中，更新操作以单个集合为目标。 MongoDB中的所有写入操作都是单个文档级别的原子操作    
可以指定标识要更新的文档的条件或过滤器。 这些过滤器使用与读取操作相同的语法      
![2](https://user-images.githubusercontent.com/19277908/59083630-a810b180-88e7-11e9-9889-fe79bf6cdd19.png)   

## Delete


#### 参考资料
[crud](https://docs.mongodb.com/manual/crud/)