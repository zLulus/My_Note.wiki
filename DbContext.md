# 基本
Code First,Model First,DB First均有DbContext         
通过继承DbContext的Entities对数据库进行操作         

功能：     
缓存：缓存从数据库里面读取的数据，减小数据库压力          
改变数据库数据：增删改查           
跟踪修改（状态）           
包含表的实体         
管理           
表实体对象的维护            

# DB First DbContext      
Entities根据.tt模板文件生成，继承于DbContext      
![1](https://cloud.githubusercontent.com/assets/19277908/21516304/eee38bf8-cd11-11e6-82bc-c6696ece0438.png)
![2](https://cloud.githubusercontent.com/assets/19277908/21516305/ef597cbe-cd11-11e6-99fc-46191b429611.png)