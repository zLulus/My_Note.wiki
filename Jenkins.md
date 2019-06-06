## 简介
Jenkins 是一个开源项目，提供了一种易于使用的持续集成系统，使开发者从繁杂的集成中解脱出来，专注于更为重要的业务逻辑实现上。同时 Jenkins 能实施监控集成中存在的错误，提供详细的日志文件和提醒功能，还能用图表的形式形象地展示项目构建的趋势和稳定性。    
Jenkins 还提供了非常丰富的插件支持，这使得 Jenkins 变得越来越强大。我们可以方便的安装各种第三方插件，从而方便快捷的集成第三方的应用。比如 Jenkins 提供了对于 IBM Rational ClearCase 的插件支持。        
此外，Jenkins 提供了丰富的管理和配置的功能，包括系统配置、管理插件、查看系统信息、系统日志、节点管理、Jenkins 命令行窗口、信息统计等功能。试试看，您就会发现 Jenkins 非常好上手使用。       
[jenkins官网](https://jenkins.io/)     

## 安装与设置
一个持续集成环境需要包括三个方面要素：代码存储库、构建过程和持续集成服务器。     
这里使用Docker安装Jenkins镜像       
在输出信息中找到秘钥    
![2](https://user-images.githubusercontent.com/19277908/59004395-00bd4d00-8809-11e9-86ba-4a8dabccd160.png)    
Jenkins在本机映射了两个端口     
![1](https://user-images.githubusercontent.com/19277908/59003856-20537600-8807-11e9-9136-d4618fdbc059.png)    
其中端口为32769为工作站点，32768是一些基本信息         
访问http://localhost:32769 ，登录页面要求输入秘钥，输入之前在命令行中的秘钥    
登录成功，开始配置工作     
这里我选择左边的推荐插件    
![3](https://user-images.githubusercontent.com/19277908/59004538-77f2e100-8809-11e9-9adf-1574ea7d43bf.png)  
![4](https://user-images.githubusercontent.com/19277908/59004539-77f2e100-8809-11e9-912d-9d1d745d048d.png)     
完成插件安装后，创建账号密码    
![5](https://user-images.githubusercontent.com/19277908/59004844-ae7d2b80-880a-11e9-816e-5336c292711e.png)     

## 使用
创建一个新任务    
![6](https://user-images.githubusercontent.com/19277908/59005049-90fc9180-880b-11e9-8163-2b88db9c9aae.png)    
完成相应配置     

## 系统管理
包括Jenkins CLI、节点、插件管理、用户管理等     
![7](https://user-images.githubusercontent.com/19277908/59005309-770f7e80-880c-11e9-811d-d8c81c956343.png)    

#### 参考资料
[基于 Jenkins 快速搭建持续集成环境](https://www.ibm.com/developerworks/cn/java/j-lo-jenkins/)      
[Jenkins Docker安装及Docker build step插件部署配置](https://www.cnblogs.com/soar1688/p/6833540.html)   
[Jenkins用户手册](https://jenkins.io/zh/doc/)    
[nkins自动化测试](http://www.jenkins.org.cn/1055.html)     