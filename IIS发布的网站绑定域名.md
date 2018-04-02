## 域名指向该服务器-IP
![image](https://user-images.githubusercontent.com/19277908/38186681-af40b36a-3686-11e8-95d5-a25bb925e80b.png)
#### 主机记录
主机记录就是域名前缀，常见用法有：   
www：解析后的域名为www.aliyun.com。   
@：直接解析主域名 aliyun.com。   
*：泛解析，匹配其他所有域名 *.aliyun.com。   
mail：将域名解析为mail.aliyun.com，通常用于解析邮箱服务器。   
二级域名：如：abc.aliyun.com，填写abc。   
手机网站：如：m.aliyun.com，填写m。   
显性URL：不支持泛解析（泛解析：将所有子域名解析到同一地址）    
#### 记录值
填写IP或者域名     
#### TTL值
生存时间(Time To Live)，DNS记录在DNS服务器上缓存时间    

## IIS设置
![image](https://user-images.githubusercontent.com/19277908/38181471-9777af48-3665-11e8-9c6e-182bbf826f56.png)