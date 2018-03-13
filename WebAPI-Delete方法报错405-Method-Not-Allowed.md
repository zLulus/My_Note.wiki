在Web.config文件中添加如下配置:     
```xaml
<system.webServer>
    <modules runAllManagedModulesForAllRequests="true">
        <remove name="WebDAVModule"/>
    </modules>
    ......
</system.webServer>
```

#### 参考资料
https://stackoverflow.com/questions/15619075/webapi-delete-not-working-405-method-not-allowed      