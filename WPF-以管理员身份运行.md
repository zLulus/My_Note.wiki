添加新文件`Application Manifest File`    
将`requestedExecutionLevel`的level从`asInvoker`改成`requireAdministrator`    
```xml
<requestedExecutionLevel level="asInvoker" uiAccess="false" />
```
修改后：
```xml
<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
```

#### 参考资料
[How to force a WPF application to run in Administrator mode](https://stackoverflow.com/questions/5276674/how-to-force-a-wpf-application-to-run-in-administrator-mode)     
[Step 6: Create and Embed an Application Manifest (UAC)](https://docs.microsoft.com/en-us/previous-versions/bb756929(v=msdn.10)?redirectedfrom=MSDN&WT.mc_id=DT-MVP-5003010)