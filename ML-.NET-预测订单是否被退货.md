## 场景
根据历史订单的退货情况，预测新订单是否被退货     
这次利用ML .NET的`数据分类`功能，将订单状态分为`退货`、`不退货`两种，计算每笔订单被退货、不被退货的概率     
需要注意的是，这里是文本数据分类，使用数据分类，而之前完成的猫狗分类，需要使用图像分类     

## 数据集
数据来自[Amazon Seller - Order Status Prediction](https://www.kaggle.com/pranalibose/amazon-seller-order-status-prediction)    
描述：BL（Boss Leathers） 是一家小型皮革制品企业，最近开始在亚马逊上销售其产品。 目前，它在印度市场注册了大约 40 个 SKU。 在过去的几个月里，它因退货而蒙受了一些损失。 现在，BL 寻求帮助来预测新订单被拒绝的可能性。 这将有助于他们采取必要的行动，从而减少损失。    
#### 原始数据
数据如下   
![0-1](https://user-images.githubusercontent.com/19277908/158748349-62ba0c65-5bc9-44c4-8968-1f43676783ae.png)     
列名从左到右依次为唯一的亚马逊订单号`order_no`、下订单的日期`order_date`、买家姓名`buyer`、收货城市`ship_city`、收货州/联邦`ship_state`、产品的唯一标识符`sku`、产品描述`description`、订购数量`quantity`、支付的总金额`item_total`、Boss Leathers 承担的运送物品的费用`shipping_fee`、付款方式：货到付款与否`cod`，最后一列是需要预测的结果，订单状态（退货、不退货）`order_status`      
#### 数据处理
这里需要对数据做一些处理，   
sku可以去掉前缀`SKU:  `       
item_total和shipping_fee包含了货币单位，需要处理成数字       
在`cod`为空的单元格填上`Not Cash On Delivery`，这样可以表示`cod`是一个枚举类型，包括货到付款和非货到付款两种形式       
得到了下图的数据    
![0-2](https://user-images.githubusercontent.com/19277908/158751375-b30f636f-5318-40ec-8e91-621a121d543b.png)    
最后因为ML .NET的自动训练模型仅支持.csv，.txt，.tsv和SQL Server数据库，我将.xlsx的文件格式转换为.txt    
![0-3](https://user-images.githubusercontent.com/19277908/158751920-462a8aba-a2bc-4bcd-8818-e09418f0f858.png)    

## 训练模型
训练方案选择数据分类    
![1](https://user-images.githubusercontent.com/19277908/158752147-ec0d573e-178d-490e-98e5-d93bc55dee07.png)   
训练环境选择本地CPU  
![2](https://user-images.githubusercontent.com/19277908/158752201-cddde5fa-563b-4c4b-9176-c3ee794c35d3.png)    
#### 数据
选择数据文件，加载数据    
![3](https://user-images.githubusercontent.com/19277908/158752573-9094945e-e7fb-49c0-ae84-8e16392c64fc.png)   
设置要预测的列为`order_status`  
![4](https://user-images.githubusercontent.com/19277908/158752806-d0d8103d-1c5e-434e-82b4-e010302a89c3.png)   
设置特征字段的属性    
![5](https://user-images.githubusercontent.com/19277908/158753008-d3342f9c-eb75-44ef-993a-27cbeb635c5c.png)   
![6](https://user-images.githubusercontent.com/19277908/158753043-88070fe2-5217-4c46-8475-e29f2b3bdce7.png)   
#### 开始训练
![7-0](https://user-images.githubusercontent.com/19277908/158753315-00caa0ae-45df-4933-868a-154f4c950593.png)   
这里我们选择的时间越长，ML .NET可能会尝试更多的算法   
从控制台可以看出来，10秒的训练时间，输出如下     
自动选择`SdcaMaximumEntropyMulti`模型                                     
```
Experiment output folder: ......
|     Trainer                              MicroAccuracy  MacroAccuracy  Duration #Iteration                     |
|0    SdcaMaximumEntropyMulti                     0.9362         0.6000       1.4          0                     |
|1    LightGbmMulti                               0.9362         0.6000       1.5          1                     |

===============================================Experiment Results=================================================
------------------------------------------------------------------------------------------------------------------
|                                                     Summary                                                    |
------------------------------------------------------------------------------------------------------------------
|ML Task: Classification                                                                                         |
|Dataset: ......\TrainData\orders_data.txt|
|Label : order_status                                                                                            |
|Total experiment time : 2.88 Secs                                                                               |
|Total number of models explored: 2                                                                              |
------------------------------------------------------------------------------------------------------------------

|                                              Top 2 models explored                                             |
------------------------------------------------------------------------------------------------------------------
|     Trainer                              MicroAccuracy  MacroAccuracy  Duration #Iteration                     |
|1    LightGbmMulti                               0.9362         0.6000       1.5          1                     |
|0    SdcaMaximumEntropyMulti                     0.9362         0.6000       1.4          0                     |
------------------------------------------------------------------------------------------------------------------

|2    FastTreeOva                                 0.9362         0.6000      11.1          2                     |
```
60秒的训练时间，输出如下      
自动选择`FastForestOva`模型      
这里模型生成有点问题，需要手动添加引用`Microsoft.ML.FastTree`      
```
Experiment output folder: ......
|     Trainer                              MicroAccuracy  MacroAccuracy  Duration #Iteration                     |
|0    SdcaMaximumEntropyMulti                     0.9362         0.6000       1.3          0                     |
|1    FastForestOva                               0.9363         0.7625      11.9          1                     |
|2    SdcaMaximumEntropyMulti                     0.9362         0.6000       2.2          2                     |
|4    SdcaMaximumEntropyMulti                     0.9362         0.6000       1.2          4                     |
|5    SdcaLogisticRegressionOva                   0.9362         0.6000       2.5          5                     |
|6    LightGbmMulti                               0.9362         0.6000       1.4          6                     |
|7    SdcaLogisticRegressionOva                   0.9362         0.6000       2.6          7                     |
|8    FastTreeOva                                 0.9362         0.6000      11.2          8                     |
|9    SdcaMaximumEntropyMulti                     0.9362         0.6000       1.3          9                     |
|10   LbfgsMaximumEntropyMulti                    0.9362         0.6000       2.3         10                     |
|11   LbfgsLogisticRegressionOva                  0.9362         0.6000       3.4         11                     |
|12   LbfgsMaximumEntropyMulti                    0.9242         0.5938       2.4         12                     |
|13   SdcaMaximumEntropyMulti                     0.9362         0.6000       2.0         13                     |
|14   LightGbmMulti                               0.9362         0.6000       1.6         14                     |
|15   SdcaMaximumEntropyMulti                     0.9362         0.6000       1.9         15                     |

===============================================Experiment Results=================================================
------------------------------------------------------------------------------------------------------------------
|                                                     Summary                                                    |
------------------------------------------------------------------------------------------------------------------
|ML Task: Classification                                                                                         |
|Dataset: ......\TrainData\orders_data.txt|
|Label : order_status                                                                                            |
|Total experiment time : 49.15 Secs                                                                              |
|Total number of models explored: 15                                                                             |
------------------------------------------------------------------------------------------------------------------

|                                              Top 5 models explored                                             |
------------------------------------------------------------------------------------------------------------------
|     Trainer                              MicroAccuracy  MacroAccuracy  Duration #Iteration                     |
|1    FastForestOva                               0.9363         0.7625      11.9          1                     |
|14   SdcaMaximumEntropyMulti                     0.9362         0.6000       1.9         14                     |
|13   LightGbmMulti                               0.9362         0.6000       1.6         13                     |
|12   SdcaMaximumEntropyMulti                     0.9362         0.6000       2.0         12                     |
|10   LbfgsLogisticRegressionOva                  0.9362         0.6000       3.4         10                     |
------------------------------------------------------------------------------------------------------------------

|16   FastForestOva                               0.9302         0.7316      12.8         16                     |
```
#### 评估
之后有一个简单的评估功能，可以迅速看一下这个模型的效果如何    
![9](https://user-images.githubusercontent.com/19277908/158756029-a33b62fc-b065-408b-9b65-eceee039ff02.png)         
最后ML .NET贴心的为我们准备了调用模型获得结果的示例代码，让我们可以快速开发   
![10](https://user-images.githubusercontent.com/19277908/158756078-296f8c36-a0b5-483c-80a1-f24c0e9e5c5d.png)   

## 调用模型完成功能
写一个UI，输入数据，并预测是否会被退货     
![11](https://user-images.githubusercontent.com/19277908/158762359-9954535b-eae1-4cd4-911b-b1a9955ce341.png)     

## 示例代码
[OrderStatusPrediction](https://github.com/zLulus/NotePractice/tree/dev3/ML%20.NET/OrderStatusPrediction)     

## 参考资料
[Microsoft.ML.Trainers.FastTree 命名空间](https://docs.microsoft.com/zh-cn/dotnet/api/microsoft.ml.trainers.fasttree?view=ml-dotnet&WT.mc_id=DT-MVP-5003010)    
[官方machinelearning-samples](https://github.com/dotnet/machinelearning-samples)      
[社区示例](https://github.com/dotnet/machinelearning-samples/blob/main/docs/COMMUNITY-SAMPLES.md)    