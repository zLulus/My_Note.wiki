## 思路
#### 1.找胶水项目     
即寻找该目标库针对.net的“翻译”项目     
比如：     
[Xamarin.Android.OpenCV](https://github.com/jeremy-ellis-tech/Xamarin.Android.OpenCV)     
[opencvsharp](https://github.com/shimat/opencvsharp)  
[OpenCvSharp](https://github.com/Kawaian/OpenCvSharp)     
可能涉及更新缓慢/版本滞后的问题     
#### 2.java
关键词：Android Bindings Library(Xamarin)     
实现.jar->.dll     
![QQ图片20200204163021](https://user-images.githubusercontent.com/19277908/73727045-a2929200-4728-11ea-8c94-a7dcf6bf0ab0.png)      
[操作视频](https://www.youtube.com/watch?v=pFv_1KeMZVs)    
[效果](https://github.com/jeremy-ellis-tech/Xamarin.Android.OpenCV)中的OpenCV.Binding项目      
Binding项目会生成.dll文件，就可以被Xamarin.Android项目引用了      
#### 3.C/C++
使用`[DllImport]`    
比如：    
[MixedProcessing](https://github.com/jeremy-ellis-tech/Xamarin.Android.OpenCV/blob/master/src/OpenCV.SDKDemo/MixedProcessing)    
[FaceDetect](https://github.com/jeremy-ellis-tech/Xamarin.Android.OpenCV/tree/master/src/OpenCV.SDKDemo/FaceDetect/)    
#### 4..net framework/.net core
找到源代码，右键属性，将项目编译成.net standard项目      