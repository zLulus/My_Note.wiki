引用

## 新增索引

调用
```
http://localhost:5000/api/ElasticsearchTest/CreateIndex?indexName=stu&indexAliasName=stuAliasName
```
查询索引结构
```
GET
http://xxxxxxx:9200/stu/_mapping
返回结果
{
    "stu": {
        "mappings": {
            "properties": {
                "email": {
                    "type": "keyword"
                },
                "id": {
                    "type": "float"
                },
                "name": {
                    "type": "keyword"
                }
            }
        }
    }
}
```

## 新增数据
```C#

```
调用
```
http://localhost:5000/api/ElasticsearchTest/AddOrUpdateData?indexAliasName=stuAliasName
```
此时查询数据
```
GET
http://xxxxxxx:9200/stu/_search
{
    "from": 0,
    "size": 1000
}
返回结果
```
{
    "took": 33,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 2,
            "relation": "eq"
        },
        "max_score": 1.0,
        "hits": [
            {
                "_index": "stu",
                "_type": "_doc",
                "_id": "1",
                "_score": 1.0,
                "_source": {
                    "id": 1,
                    "name": "Student1",
                    "email": "11111@qq.com"
                }
            },
            {
                "_index": "stu",
                "_type": "_doc",
                "_id": "2",
                "_score": 1.0,
                "_source": {
                    "id": 2,
                    "name": "Student2",
                    "email": "2222@qq.com"
                }
            }
        ]
    }
}
```
```

## 查询
调用
```
http://localhost:5000/api/ElasticsearchTest/Get?indexAliasName=stuAliasName&name=1
```
返回结果
```
[{"id":1,"name":"Student1","email":"11111@qq.com"},{"id":2,"name":"Student2","email":"2222@qq.com"}]
```

## 删除数据
调用
```
http://localhost:5000/api/ElasticsearchTest/DeleteData?indexAliasName=stuAliasName
```
此时再查询数据，只剩下id为2的数据了