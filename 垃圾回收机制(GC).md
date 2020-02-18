GC仅针对`托管代码`。     
垃圾收集器的执行原理：周期性地遍历应用中所有对象的列表。在这个搜索过程中，凡是发现没有被引用的对象，都将准备予以销毁。    
[GC.Collect](https://docs.microsoft.com/en-us/dotnet/api/system.gc.collect?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)立即执行垃圾回收操作。     

#### 参考资料
[GC Class](https://docs.microsoft.com/en-us/dotnet/api/system.gc?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)