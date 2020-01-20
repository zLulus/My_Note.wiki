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

## 报错处理
```C#
ImageReader mImageReader = ImageReader.NewInstance(width, height, ImageFormatType.Jpeg, 1);
virtualDisplay = mediaProjection.CreateVirtualDisplay("ScreenCapture",
	width, height, screenDensity,
	(DisplayFlags)VirtualDisplayFlags.AutoMirror, mImageReader.Surface, null, null);
Image image = mImageReader.AcquireLatestImage();
```
设置截图高宽时报错     
```
RGBA override BLOB format buffer should have height == width
```
这里是说截图时高宽不一致->要求高宽一致    
取高宽中的较大值为截图时的高宽，获得截图内容，就不会报错    
即
```C#
var max= ScreenWidth > ScreenHeight ? ScreenWidth : ScreenHeight;
width = max;
height = max;
```

则此时，如果是竖屏截图，宽<高，图片的左右两边会留黑（因为按照高X高的尺寸获得的截图）   
如果是横屏截图，宽>高，图片的上下两边留黑    
需要进行裁剪后使用       
以1980X1080的手机举例

