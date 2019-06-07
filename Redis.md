## 简介
Redis 是一个开源（BSD许可）的，内存中的数据结构存储系统(key-value存储系统)，它可以用作数据库、缓存和消息中间件    
它支持多种类型的数据结构，如 字符串（strings）， 散列（hashes）， 列表（lists）， 集合（sets）， 有序集合（sorted sets） 与范围查询， bitmaps， hyperloglogs 和 地理空间（geospatial） 索引半径查询       
Redis 内置了复制（replication），LUA脚本（Lua scripting）， LRU驱动事件（LRU eviction），事务（transactions） 和不同级别的磁盘持久化（persistence）， 并通过 Redis哨兵（Sentinel）和自动分区（Cluster）提供高可用性（high availability）    

# Redis资源
Redis下载(这里都是封装好的基于windows的redis服务，也可以通过Docker安装)     
https://github.com/dmajkic/redis/downloads         
https://github.com/MicrosoftArchive/redis/releases       
[入门](http://www.yiibai.com/redis/redis_quick_guide.html)        
[官网](http://redis.io/)         
管理工具:Redis Desktop Manager    

# 文件介绍：
redis-benchmark.exe         #基准测试  
redis-check-aof.exe         # aof         
redischeck-dump.exe        # dump
redis-cli.exe               # 客户端      
redis-server.exe            # 服务器      
redis.windows.conf          # 配置文件     

# 基本使用
双击redis-server.exe    
![1](https://cloud.githubusercontent.com/assets/19277908/21559760/099d0c4a-ce8d-11e6-9629-ba9fa607dcb8.png)   
测试：使用redis-cli.exe          
![2](https://cloud.githubusercontent.com/assets/19277908/21559761/099d545c-ce8d-11e6-9514-96bcd31e1051.png)   

## Redis命令
[commands](https://redis.io/commands)   

## 各语言客户端
[各语言客户端](http://www.redis.cn/clients.html)     

## 文档集合
[文档](http://www.redis.cn/documentation.html)     