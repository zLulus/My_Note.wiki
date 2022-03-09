本文将使用ML .NET的`图像分类`对猫狗的图像数据进行训练，得到模型；   
并且开发一个简单的识别程序用来识别猫咪和狗狗。    

## 流程
根据[什么是 ML.NET 以及它如何工作？](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/how-does-mldotnet-work?WT.mc_id=DT-MVP-5003010)中的描述，我们知道，工作流如图：     
<img width="550" alt="1" src="https://user-images.githubusercontent.com/19277908/156911994-fd81fad7-1f02-4569-875f-2a0942e87955.png">    
这里我按照我的理解重新画了一幅：   
![2](https://user-images.githubusercontent.com/19277908/156912050-beb59b21-2537-4f1d-a368-0969c9aac417.png)    
首先我们需要准备训练数据集和测试数据集；   
然后通过训练数据集进行训练，获得训练模型；   
之后检验模型是否合格；  
如果合格，投入使用；   
如果不合格，重新设计训练数据集的数据，或者调参，重新训练，直至合格。   

## 数据集来源
在[kaggle Dogs vs. Cats](https://www.kaggle.com/c/dogs-vs-cats/overview)中下载`train.zip`和`test1.zip`，   
其中`train.zip`中的图像用于训练，`test1.zip`用于测试、检验模型是否可用。   
下载解压之后`train.zip`得到了很多图像    
![3](https://user-images.githubusercontent.com/19277908/156912087-a400a89d-02f8-4b08-9e20-f296ba20523f.png)    
根据图像名称，将猫咪和狗狗的图像分成两个文件夹`猫`和`狗`   
![5](https://user-images.githubusercontent.com/19277908/156912241-840cbfd0-82fd-4bfe-bde4-b657b95b205f.png)   
![6](https://user-images.githubusercontent.com/19277908/156912237-590b6d7c-da58-41c2-b7b5-970855980d15.png)  
![7](https://user-images.githubusercontent.com/19277908/156912330-9e74136e-8133-4bec-90b7-ecde0870f66d.png)   

## 开始分类训练
在项目中，创建训练模型    
![6](https://user-images.githubusercontent.com/19277908/156912147-e8e6d2c7-e6ff-42a6-a2f8-06b168e19724.png)    
如图所示，进入一个可视化的配置页面，在方案一栏选择`图像分类`    
![7](https://user-images.githubusercontent.com/19277908/156912173-418fc54a-15bd-47e9-a59f-f08a086df332.png)   
第二步选择训练环境，选择本地CPU    
如果有条件使用`Azure`的话，可以选择通过`Azure`进行训练    
![10](https://user-images.githubusercontent.com/19277908/156912341-0a3e8681-f501-4dc8-b6e7-37dc3a12e023.png)   
也可以选择本地GPU进行训练，点击`检查兼容性`可以看到提示，根据提示可以确定本机是否支持训练，并且得知需要安装的内容    
![11](https://user-images.githubusercontent.com/19277908/156912433-e7e9340f-2a72-4856-b873-679b86bc5aaa.png)   
第三步选择准备好的训练数据集    
![12](https://user-images.githubusercontent.com/19277908/156912467-c4434779-35c3-4a6c-a14b-0524669e0522.png)    
根据左边的提示，只需要按照文件夹目录，将不同分类的图像放置到不同的文件夹下即可，这点在准备数据的时候已经完成    
第四步，开始训练   
![13](https://user-images.githubusercontent.com/19277908/156912506-02eb3aca-b427-4fe6-8309-d4dd06c046eb.png)    
这里我使用开发机训练了大概1.7天左右的时间，完成了训练      
训练结束后有一个简单的测试功能，    
![14](https://user-images.githubusercontent.com/19277908/157344831-b112c7fb-8984-4cae-a4ff-42827c14bf32.png)     
如果对于结果不满意，可以重新训练    
我们也可以通过准备好的测试数据集`test1.zip`中的图像进行检验    

最后ML .NET给出了一个使用模型的代码段     
```C#
//Load sample data
var sampleData = new CatAndDogMLModel.ModelInput()
{
    //想要识别的图像路径
    ImageSource = @"...\TrainData\狗\dog.0.jpg",
};

//Load model and predict output
//获得识别结果
var result = CatAndDogMLModel.Predict(sampleData);
```
识别结果有`Prediction`这个最终结果，也有`Score`这样的各个分类的分数集合       
当`Score`分数相差较小的时候，可能是识别效果不好或者识别出错    
比如拿一张既不是猫也不是狗的图像进行识别，得到的分数几乎相同，此时应该处理为`无法识别为猫或者狗`     
至此，我们可以使用训练好的模型了。    

## 调用模型完成功能
制作一个简单的输入-输出功能，调用模型，完成功能    
![15](https://user-images.githubusercontent.com/19277908/157345375-588fd046-f98e-4b28-8b6e-c32df229c57a.png)    

## 评估与重新训练
与价格预测篇基本类似，不再赘述    
注意这次使用的算法是`MLContext.MulticlassClassification`，所以评估也应该使用`MLContext.MulticlassClassification.Evaluate`     

## 总结
可以看出，`ML .NET`降低了机器学习的复杂度，使对机器学习零基础的开发也可以无压力使用机器学习完成一些工作   
我们只需要通过快速学习，了解ML .NET可以完成哪些工作，并通过简单的可视化页面输入数据，选择算法，就可以完成工作    
同时，如果对机器学习有一定了解，也可以更改代码，调参，得到更好的模型    

#### 示例代码
[CatAndDogClassification](https://github.com/zLulus/NotePractice/tree/dev3/ML%20.NET/CatAndDogClassification)   

#### 参考资料
[10分钟快速入门](https://dotnet.microsoft.com/zh-cn/learn/ml-dotnet/get-started-tutorial/intro?WT.mc_id=DT-MVP-5003010)      
[官方示例machinelearning-samples](https://github.com/dotnet/machinelearning-samples?WT.mc_id=DT-MVP-5003010)     
[教程：通过 ML.NET 图像分类 API 使用迁移学习自动进行肉眼检查](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/tutorials/image-classification-api-transfer-learning?WT.mc_id=DT-MVP-5003010)       
