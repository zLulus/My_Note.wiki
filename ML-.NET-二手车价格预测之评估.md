在模型生成后，可以通过`Evaluate`方法进行评估   
```C#
//注意，这里使用txt或者tsv格式的文件
string testCsvPath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "TrainData", "test-data2.txt");
string modelDirectory = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Model");
string modelPath = Path.Combine(modelDirectory, "UsedCarsPricePredictionMLModel.zip");

MLContext mlContext = new MLContext(seed: 0);

ITransformer loadedModel = mlContext.Model.Load(modelPath, out _);

var testDataView = mlContext.Data.LoadFromTextFile<ModelInput>(testCsvPath, hasHeader: true);
//https://docs.microsoft.com/zh-cn/dotnet/api/microsoft.ml.data.regressionmetrics?view=ml-dotnet&WT.mc_id=DT-MVP-5003010
var testMetrics = mlContext.Regression.Evaluate(loadedModel.Transform(testDataView), labelColumnName: "Price");

//获取模型的绝对损失
vm.MeanAbsoluteError = testMetrics.MeanAbsoluteError;
//获取模型的平方损失
vm.MeanSquaredError = testMetrics.MeanSquaredError;
//获取均方根损失（或 RMS），它是 L2 损失 MeanSquaredError 的平方根
vm.RootMeanSquaredError = testMetrics.RootMeanSquaredError;
//获取用户定义的丢失函数的结果
vm.LossFunction = testMetrics.LossFunction;
//获取模型的 R 平方值，也称为决定系数。 R-Squared 接近 1 表示模型拟合度更好。
vm.RSquared = testMetrics.RSquared;
```
评估结果如图    
![1](https://user-images.githubusercontent.com/19277908/157002495-6922bd2c-c048-4cef-aaf7-63144c406868.png)   

由于训练模型的时候使用的是`MlContext.Regression.Trainers.LightGbm`，所以评估也应该使用对应的方法`MlContext.Regression.Evaluate`       
ML .NET提供了很多训练算法，可以在[这里](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/how-does-mldotnet-work?WT.mc_id=DT-MVP-5003010#mlnet-architecture)查看，包括：    
```
二元分类 BinaryClassificationCatalog
多类分类 MulticlassClassificationCatalog
异常情况检测 AnomalyDetectionCatalog
聚类分析 ClusteringCatalog
预测 ForecastingCatalog
排名 RankingCatalog
回归测试 RegressionCatalog
建议 RecommendationCatalog
TimeSeries TimeSeriesCatalog
```

#### 示例代码
[示例代码](https://github.com/zLulus/NotePractice/blob/dev3/ML%20.NET/UsedCarsPricePrediction/UsedCarsPricePrediction.Client/MainWindow.xaml.cs)

#### 参考资料
[RegressionCatalog.Evaluate(IDataView, String, String) 方法](https://docs.microsoft.com/zh-cn/dotnet/api/microsoft.ml.regressioncatalog.evaluate?view=ml-dotnet&WT.mc_id=DT-MVP-5003010)    
[RegressionMetrics 类](https://docs.microsoft.com/zh-cn/dotnet/api/microsoft.ml.data.regressionmetrics?view=ml-dotnet&WT.mc_id=DT-MVP-5003010)   
[10分钟快速入门](https://dotnet.microsoft.com/zh-cn/learn/ml-dotnet/get-started-tutorial/intro?WT.mc_id=DT-MVP-5003010)      
[什么是 ML.NET 以及它如何工作？](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/how-does-mldotnet-work?WT.mc_id=DT-MVP-5003010)    
[官方示例machinelearning-samples](https://github.com/dotnet/machinelearning-samples?WT.mc_id=DT-MVP-5003010)     
[教程：将回归与 ML.NET 配合使用以预测价格](https://docs.microsoft.com/zh-cn/dotnet/machine-learning/tutorials/predict-prices?WT.mc_id=DT-MVP-5003010) 