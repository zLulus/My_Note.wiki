## 简介
Jenkins 是一个开源项目，提供了一种易于使用的持续集成系统，使开发者从繁杂的集成中解脱出来，专注于更为重要的业务逻辑实现上。同时 Jenkins 能实施监控集成中存在的错误，提供详细的日志文件和提醒功能，还能用图表的形式形象地展示项目构建的趋势和稳定性。 
Jenkins 还提供了非常丰富的插件支持，这使得 Jenkins 变得越来越强大。我们可以方便的安装各种第三方插件，从而方便快捷的集成第三方的应用。比如 Jenkins 提供了对于 IBM Rational ClearCase 的插件支持。      
此外，Jenkins 提供了丰富的管理和配置的功能，包括系统配置、管理插件、查看系统信息、系统日志、节点管理、Jenkins 命令行窗口、信息统计等功能。试试看，您就会发现 Jenkins 非常好上手使用。     
[jenkins官网](https://jenkins.io/)   

## 使用
一个持续集成环境需要包括三个方面要素：代码存储库、构建过程和持续集成服务器。    
这里使用Docker安装Jenkins镜像    
Jenkins在本机映射了两个端口    
![1](https://user-images.githubusercontent.com/19277908/59003856-20537600-8807-11e9-9136-d4618fdbc059.png)    
其中端口为32769为工作站点，32768是一些基本信息        


#### 参考资料
[基于 Jenkins 快速搭建持续集成环境](https://www.ibm.com/developerworks/cn/java/j-lo-jenkins/)   