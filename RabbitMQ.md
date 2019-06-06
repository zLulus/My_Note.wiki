## 简介
RabbitMQ是轻量级的，并且易于在内部和云中部署。 它支持多种消息传递协议。 RabbitMQ可以部署在分布式和联合配置中，以满足高规模，高可用性要求    
RabbitMQ支持在许多操作系统和云环境中运行，并为大多数流行语言提供各种开发人员工具   
[官网](https://www.rabbitmq.com)    

## 基础知识
来自官方的[基础知识](https://www.rabbitmq.com/getstarted.html)   
RabbitMQ是一个消息代理：它接受和转发消息     
您可以将其视为邮局：当您将要发布的邮件放在邮箱中时，您可以确定RabbitMQ最终会将邮件发送给您的收件人     
RabbitMQ和邮局之间的主要区别在于它不处理纸张，而是接受，存储和转发二进制blob数据 - 消息    
#### 术语
制作(Producing)只不过是发送。 发送消息的程序是生产者(producer)：   
![1](https://user-images.githubusercontent.com/19277908/59010931-86012b80-8822-11e9-8c52-bcf2e7a71571.png)   
队列(queue)是RabbitMQ中的邮箱的名称。 虽然消息流经RabbitMQ和您的应用程序，但它们只能存储在队列中。 队列只受主机的内存和磁盘限制的约束，它本质上是一个大的消息缓冲区。 许多生产者可以发送到一个队列的消息，并且许多消费者可以尝试从一个队列接收数据。 这就是我们代表队列的方式：   
![2](https://user-images.githubusercontent.com/19277908/59010932-8699c200-8822-11e9-967d-48838cc6b89e.png)   
消费(Consuming)与接受有类似的意义。 消费者(consumer)是一个主要等待接收消息的程序：   
![3](https://user-images.githubusercontent.com/19277908/59010934-87325880-8822-11e9-8d7f-b2dd42dc8b94.png)   
请注意，生产者，消费者和代理不必驻留在同一主机上; 实际上在大多数应用中他们没有。    
应用程序也可以是生产者和消费者。     

## 安装Server
使用Docker安装RabbitMQ镜像（RabbitMQ Server）   
[rabbitmq](https://hub.docker.com/_/rabbitmq/)    
设置账号密码

## 使用C#实现Client
