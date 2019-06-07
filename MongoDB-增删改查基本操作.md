可以使用Navicat/powershell来操作    

## Insert
#### insertMany()
```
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
```
db.inventory.insertOne(
   { item: "book", qty: 25, status: "C",
       size: { h: 16, w: 20, uom: "cm" }, tags: [ "blank", "red" ] }
);
```

## Query
#### find()
```
# 查询全部
db.inventory.find( {} )
# 查询status="D"的
db.inventory.find( { status: "D" } )
# 查询同时符合下面三种条件的(匹配嵌入式文档)
db.inventory.find( { size: { h: 14, w: 21, uom: "cm" } } )
# 匹配嵌入文档中的字段
db.inventory.find( { "size.uom": "in" } )
# 匹配数组中的元素:只有tags中有"red"即可
db.inventory.find( { tags: "red" } )
# 完全匹配数组："red"有且仅有"red", "blank"
db.inventory.find( { tags: ["red", "blank"] } )
# 拥有任一
db.inventory.find( { tags: "red" || "plain" } )   
```

## 参考资料
[Getting Started](https://docs.mongodb.com/manual/tutorial/getting-started/)