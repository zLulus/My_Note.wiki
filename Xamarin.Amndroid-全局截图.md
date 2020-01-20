全局截图=app外也可以截图，需要授权    
关键词：Media Projection API     

官方示例[Xamarin.Android - ScreenCapture](https://docs.microsoft.com/en-us/samples/xamarin/monodroid-samples/android50-screencapture?WT.mc_id=DT-MVP-5003010)      
大致流程是
```
检查权限
    没有权限就申请
        callback确认权限申请结果，如果通过，则进行截图
    有权限直接截图
```

## Tip
