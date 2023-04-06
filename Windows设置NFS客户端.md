步骤如下：   
1.安装NFS client  
2.执行命令  
```
mount \\nfs_service_ip\folder_name target_disk
```
3.修改注册表下面两个参数   
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default\AnonymousUid
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default\AnonymousGid
```
网上说修改到`mount`命令查询到的数值，但是经过测试，需要修改到0。    
当用户匿名连接到mount时，显示Uid为-2，因为在DWORD值中不能有负数，你需要把它设置为0。    
测试的操作系统为Windows server 2012。    
另外注意开端口号，2049, 111, 20048, 2048, 134, 1234。   

#### 参考资料
[Mounting NFS Share on Windows 10 & 11 with Write Access](https://ibexoft.com/mounting-nfs-share-on-windows-10-with-write-access/)   