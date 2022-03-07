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