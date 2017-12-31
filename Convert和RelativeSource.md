前台引用命名空间，实例化静态资源，绑定给style   
![1](https://user-images.githubusercontent.com/19277908/33651093-9283b954-da9f-11e7-831f-3e1b6e343b14.png)   
后台convert类实现接口IValueConverter    
方法Convert是值->UI   
方法ConvertBack是UI->值    
初始化走Convert   
![2](https://user-images.githubusercontent.com/19277908/33651094-92c74976-da9f-11e7-8975-4c7b8a2b64ad.png)   
