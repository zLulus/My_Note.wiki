## 
Docker:高速创新的企业集装箱平台,在任何地方安全地构建，共享和运行任何应用程序   
简单来说，完成操作系统（软件）的复制粘贴   
[Docker官网](https://www.docker.com/)  
Docker Hub:下载镜像   
[Docker Hub](https://hub.docker.com/)    
  
## 安装镜像
以MongoDB Image为例，在Docker Hub中搜索[mongo](https://hub.docker.com/_/mongo)     
![2](https://user-images.githubusercontent.com/19277908/58684323-6a4fde00-8367-11e9-9224-1d4e541e2310.png)    
一个容器需要pull,create，所以直接执行create命令也是可以的（会自动pull）    
```
docker container create mongo:4.1.12
```
如果不太清楚使用，可以查看官方文档，或者使用help命令查看帮助    
![3](https://user-images.githubusercontent.com/19277908/58684327-6ae87480-8367-11e9-9daf-09b5c390aeee.png)   
![4](https://user-images.githubusercontent.com/19277908/58684328-6b810b00-8367-11e9-9c2c-c86cfd0e5fbf.png)    

## 将镜像映射到本机
运行Docker Desktop,登录Docker上注册的账号   
右键菜单栏中打开Kitematic   
通过Kitematic完成映射（可以在powershell中通过命令行完成）    
![5](https://user-images.githubusercontent.com/19277908/58684451-d0d4fc00-8367-11e9-9828-eb36c94933cd.png)  
![6](https://user-images.githubusercontent.com/19277908/58684452-d0d4fc00-8367-11e9-8360-d545a074d7bb.png)   
然后就可以像在本机一样访问镜像啦    
![7](https://user-images.githubusercontent.com/19277908/58684475-e3e7cc00-8367-11e9-91d7-79cfa4808c3d.png)   

## 连接
我们希望能在powershell中连接MongoDB并执行一些数据库操作    
根据help，我们应该执行exec命令，并且指定command(bash:命令行)  
![8](https://user-images.githubusercontent.com/19277908/58684712-ab94bd80-8368-11e9-893c-b3135ada358a.png)   
```
docker container exec -it mongo bash
```
然后我们连接了MongoDB，从这里开始，需要输入MongoDB的命令    
![9](https://user-images.githubusercontent.com/19277908/58684880-5016ff80-8369-11e9-91b7-061d2b9aeb3a.png)  
所以我们需要查看MongoDB的官方文档，完成自己的目标   
![10](https://user-images.githubusercontent.com/19277908/58685003-c582d000-8369-11e9-8328-14429c0875e1.png)   

