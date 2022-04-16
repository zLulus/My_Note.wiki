结论：   
Microsoft.ML 仅适用于 x64    
ML.NET 和 Tensor 流只能在 .NET CORE 中正常工作，而不是在 .NET Framework中   
项目需要引用SciSharp.TensorFlow.Redist   
需要安装环境：Microsoft Visual C++ redistributable、tensorflow  

参考资料     
[Unable to load DLL 'tensorflow' or one of its dependencies (ML.NET)](https://stackoverflow.com/questions/58549580/unable-to-load-dll-tensorflow-or-one-of-its-dependencies-ml-net)    
[c# - 无法加载 DLL 'tensorflow' 或其依赖项之一 (ML.NET)](https://www.coder.work/article/6218502)   
[ML.Net is not able to load Tensorflow GPU DLL...](https://github.com/dotnet/machinelearning/issues/871)   
[win10上安装tensorflow(cpu版本)](https://blog.csdn.net/qq_42196241/article/details/121234714)     