具体报错如下
```
{Type: search_phase_execution_exception Reason: "all shards failed" CausedBy: "Type: illegal_argument_exception Reason: "Result window is too large, from + size must be less than or equal to: [10000] but was [16000]. See the scroll api for a more efficient way to request large data sets. This limit can be set by changing the [index.max_result_window] index level setting." CausedBy: "Type: illegal_argument_exception Reason: "Result window is too large, from + size must be less than or equal to: [10000] but was [16000]. See the scroll api for a more efficient way to request large data sets. This limit can be set by changing the [index.max_result_window] index level setting."""}
```
根据[ElasticSearch: Result window is too large](https://stackoverflow.com/questions/61237508/elasticsearch-result-window-is-too-large)，有三种解决方案：
#### 1.使用Scroll（官方不推荐）
[资料](https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html#scroll-search-results)
#### 2.使用Search after
[资料](https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html#search-after)
#### 3.设置index的`max_result_window`
```
http://你的ES IP地址:9200/index名称/_settings
PUT
Body:
{
    "max_result_window": "10000000"
}
```
返回结果
```
{
    "acknowledged": true
}
```