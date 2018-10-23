# 连接数据库
![1](https://cloud.githubusercontent.com/assets/19277908/21515867/34ac0420-cd0e-11e6-8bd0-d89d23da2789.png)
![2](https://cloud.githubusercontent.com/assets/19277908/21515868/3564f912-cd0e-11e6-8d12-cd9b39794009.png)
![3](https://cloud.githubusercontent.com/assets/19277908/21515871/3896f11c-cd0e-11e6-98bc-51a4b00e95c5.png)
![4](https://cloud.githubusercontent.com/assets/19277908/21515874/3ab559b6-cd0e-11e6-8757-f0eb890ba9cf.png)        
生成结果   
并没有一个可视化界面（Model First有）         
![5](https://cloud.githubusercontent.com/assets/19277908/21515875/3c4050c4-cd0e-11e6-9460-cdb96656b2ee.png)

# 其他
1   
连接数据库之后，可以采用migration管理            
第一次add-migration XXX 会添加已有表，注释掉，更新数据库即可               
（其实也可以连接空DB，然后全部Code First）        
2    
设置为"关闭初始化"（以下是.net framework的写法）
```C#
protected void Application_Start()
{
    //关闭初始化        
    System.Data.Entity.Database.SetInitializer<CMSModels.MvcXOCMSContext>(null);
}
```
#### 参考资料
http://www.cnblogs.com/gangtienanzi/p/3335100.html