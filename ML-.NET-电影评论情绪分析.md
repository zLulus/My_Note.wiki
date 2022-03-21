## 场景
给出一段电影评价的文字，判断其对电影的评价是积极的还是消极的       
虽然业务场景和之前的博客不同，但是实际上和[ML .NET 预测订单是否被退货](https://github.com/zLulus/My_Note/wiki/ML-.NET-%E9%A2%84%E6%B5%8B%E8%AE%A2%E5%8D%95%E6%98%AF%E5%90%A6%E8%A2%AB%E9%80%80%E8%B4%A7)的内核是一样的，都是`文本数据分类`    
输入一些`特征`和`结果`，进行训练，之后使用模型，通过特征，推断结果    

## 训练数据
数据来自[IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)，包含两列评论`review`和情绪`sentiment`    
训练数据不需要额外处理     
![1](https://user-images.githubusercontent.com/19277908/159213515-1c8dee9c-ccda-4335-beb4-c3ab134bc833.png)     
实际上也可以使用中文的训练数据，在豆瓣等电影评论网站爬取即可       

## 训练模型
训练方案选择数据分类    
![1](https://user-images.githubusercontent.com/19277908/158752147-ec0d573e-178d-490e-98e5-d93bc55dee07.png)   
训练环境选择本地CPU  
![2](https://user-images.githubusercontent.com/19277908/158752201-cddde5fa-563b-4c4b-9176-c3ee794c35d3.png)    
#### 数据
选择数据文件，加载数据    

设置要预测的列为`sentiment`  

设置特征字段的属性   

#### 开始训练
#### 评估
之后有一个简单的评估功能，可以迅速看一下这个模型的效果如何    

最后ML .NET贴心的为我们准备了调用模型获得结果的示例代码，让我们可以快速开发   
![10](https://user-images.githubusercontent.com/19277908/158756078-296f8c36-a0b5-483c-80a1-f24c0e9e5c5d.png)   

## 调用模型完成功能
写一个UI，输入数据，并推荐评论的情绪是否积极

## 示例代码
[MovieSentiment](https://github.com/zLulus/NotePractice/tree/dev3/ML%20.NET/MovieSentiment)     

## 参考资料
[使用 ML.NET CLI 分析情绪](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/tutorials/sentiment-analysis-cli?WT.mc_id=DT-MVP-5003010)    
[官方machinelearning-samples](https://github.com/dotnet/machinelearning-samples)      
[社区示例](https://github.com/dotnet/machinelearning-samples/blob/main/docs/COMMUNITY-SAMPLES.md)       