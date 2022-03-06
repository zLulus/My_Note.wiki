本文将使用ML .NET的`回归模型`对二手车的价格进行训练，得到模型；  
并且开发一个简单的预测程序用来预测二手车的价格。    

## 数据集来源
在[kaggle Used Cars Price Prediction](https://www.kaggle.com/avikasliwal/used-cars-price-prediction)中下载`train-data.csv`和`test-data.csv`，     
其中`train-data.csv`用于训练，`test-data.csv`用于评估    
打开`train-data.csv`进行查看，     
![1](https://user-images.githubusercontent.com/19277908/156920081-9c0a5ea9-8452-476d-bc88-e636985c202b.png)      
训练数据从左到右的列分别表示，序号、名称、所在地、年份、行驶车程、汽油种类、手动挡/自动挡、转手次数、里程、引擎、马力、座位、购买新车价格、当前价格         
接下来对`train-data.csv`做一定的处理，      
由于`New_Price`的数据不完整，且较少，将`New_Price`列去掉（这里也可以选择补齐数据）    
由于`Mileage`列存在单位不同的问题，将`Mileage`列去掉（这里也可以选择对数据进行修改，保证数据一致）   

## 开始训练
在项目中，创建训练模型     
![4](https://user-images.githubusercontent.com/19277908/156919467-309e29c3-d11f-42ec-966d-5b784bb3010f.png)    
如图所示，进入一个可视化的配置页面，在方案一栏选择`值预测`     
![5](https://user-images.githubusercontent.com/19277908/156919559-228147e7-ad30-4632-95d6-0042257f1c2c.png)    
训练环境选择本地CPU    
![6](https://user-images.githubusercontent.com/19277908/156919531-f809fd6a-cae3-448e-aafc-c0e3bed806b8.png)   
接下来选择数据源，数据源可以是`.csv`文件，`.tsv`文件，`.txt`文件，也可以是`SQL Server`数据库    
这里我们选择`.csv`文件    
![7](https://user-images.githubusercontent.com/19277908/156920251-37f381ca-02ac-4780-abd2-f030d869508d.png)    
读取文件后，选择`高级数据选项`，设置字段的具体作用   
第一列是序号，是不需要的数据    
第二列`Name`开始，到`New Price`都是影响二手车价格的因素，故设置为`Feature`   
其中`Fuel_Type`、`Transmission`、`Owner_Type`为枚举字段，故勾选`分类`   
最后一列为我们想要预测的数据，二手车价格，故设置为`Label`   
最后为所有字段选择正确的数据类型，布尔、数字或者字符串     
![8](https://user-images.githubusercontent.com/19277908/156920303-a4df5374-8e83-4499-b09a-7c0672288d0c.png)   
![9](https://user-images.githubusercontent.com/19277908/156920315-a89df27c-5ae5-44a6-995a-85e55ca22005.png)    
接下来ML .NET会进行一个简单的训练，为我们选择合适的模型和参数    
![11](https://user-images.githubusercontent.com/19277908/156920369-ec1c2a5e-c148-42c8-8d80-59b8b80abf67.png)    
如果对训练结果不满意，可以增加训练时间，反复训练    
以下是训练100秒后的结果    
![12](https://user-images.githubusercontent.com/19277908/156920464-cf00222a-4023-48d8-b8d9-0e819f2e676d.png)    
接下来有个预估功能，可以进行简单测试，如果不满意结果，就继续回到上一步重新训练    
![13](https://user-images.githubusercontent.com/19277908/156920548-e9deb652-5ccb-4e55-889f-b2c3d143d60b.png)    
训练完成后，获得模型`UsedCarsPricePredictionMLModel.zip`    

## 调用模型完成功能
写一个UI，输入数据，并预测价格    
![15](https://user-images.githubusercontent.com/19277908/156925501-7fa23fa5-c852-4195-9dc8-ebbafe97b5df.png)    
在`UsedCarsPricePredictionMLModel.consumption.cs`文件中，    
先读取模型文件，加载模型    
```C#
private static PredictionEngine<ModelInput, ModelOutput> CreatePredictEngine()
{
    var mlContext = new MLContext();
    ITransformer mlModel = mlContext.Model.Load(MLNetModelPath, out var _);
    return mlContext.Model.CreatePredictionEngine<ModelInput, ModelOutput>(mlModel);
}
```
然后调用`Predict`方法，进行预测     
```C#
var predEngine = PredictEngine.Value;
return predEngine.Predict(input);
```
注意可以加载一次模型对象，然后重复利用，节省时间    

## 再次训练与参数调整
在`UsedCarsPricePredictionMLModel.training.cs`文件下，有训练设置与训练模型的方法    
BuildPipeline方法中是根据可视化配置自动生成的训练设置，包括选择了哪些参数，预测的字段是什么，    
以及调用`LightGbm`方法，参数配置为
```C#
{
    NumberOfLeaves=17,
    MinimumExampleCountPerLeaf=25,
    NumberOfIterations=6019,
    MaximumBinCountPerFeature=24,
    LearningRate=1F,
    LabelColumnName=@"Price",
    FeatureColumnName=@"Features",
    Booster=new GradientBooster.Options()
    {
        SubsampleFraction=0.706948120047722F,
        FeatureFraction=0.521537449021549F,
        L1Regularization=0.00247814105551342F,
        L2Regularization=0.00137211480690565F
    }
}
```
这些都是由ML .NET自动生成好的推荐配置参数，如果本身对机器学习有所研究，可以在此基础上进行修改，以达到优化模型的作用    
完整训练代码如下    
```C#
public static IEstimator<ITransformer> BuildPipeline(MLContext mlContext)
{
    // Data process configuration with pipeline data transformations
    var pipeline = mlContext.Transforms.Categorical.OneHotEncoding(new []{new InputOutputColumnPair(@"Fuel_Type", @"Fuel_Type"),new InputOutputColumnPair(@"Transmission", @"Transmission"),new InputOutputColumnPair(@"Owner_Type", @"Owner_Type")})      
                            .Append(mlContext.Transforms.ReplaceMissingValues(new []{new InputOutputColumnPair(@"Year", @"Year"),new InputOutputColumnPair(@"Kilometers_Driven", @"Kilometers_Driven"),new InputOutputColumnPair(@"Seats", @"Seats")}))      
                            .Append(mlContext.Transforms.Text.FeaturizeText(@"Name", @"Name"))      
                            .Append(mlContext.Transforms.Text.FeaturizeText(@"Location", @"Location"))      
                            .Append(mlContext.Transforms.Text.FeaturizeText(@"Engine", @"Engine"))      
                            .Append(mlContext.Transforms.Text.FeaturizeText(@"Power", @"Power"))      
                            .Append(mlContext.Transforms.Concatenate(@"Features", new []{@"Fuel_Type",@"Transmission",@"Owner_Type",@"Year",@"Kilometers_Driven",@"Seats",@"Name",@"Location",@"Engine",@"Power"}))      
                            .Append(mlContext.Regression.Trainers.LightGbm(new LightGbmRegressionTrainer.Options(){NumberOfLeaves=17,MinimumExampleCountPerLeaf=25,NumberOfIterations=6019,MaximumBinCountPerFeature=24,LearningRate=1F,LabelColumnName=@"Price",FeatureColumnName=@"Features",Booster=new GradientBooster.Options(){SubsampleFraction=0.706948120047722F,FeatureFraction=0.521537449021549F,L1Regularization=0.00247814105551342F,L2Regularization=0.00137211480690565F}}));

    return pipeline;
}
```
之后可以调用`RetrainPipeline`方法再次训练，得到新的模型     
```C#
public static ITransformer RetrainPipeline(MLContext context, IDataView trainData)
{
    var pipeline = BuildPipeline(context);
    var model = pipeline.Fit(trainData);

    return model;
}
```


#### 示例代码
[UsedCarsPricePrediction](https://github.com/zLulus/NotePractice/tree/dev3/ML%20.NET/UsedCarsPricePrediction)   

#### 参考资料
[10分钟快速入门](https://dotnet.microsoft.com/zh-cn/learn/ml-dotnet/get-started-tutorial/intro?WT.mc_id=DT-MVP-5003010)     
[官方示例machinelearning-samples](https://github.com/dotnet/machinelearning-samples?WT.mc_id=DT-MVP-5003010)     
[教程：将回归与 ML.NET 配合使用以预测价格](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/tutorials/predict-prices?WT.mc_id=DT-MVP-5003010)    