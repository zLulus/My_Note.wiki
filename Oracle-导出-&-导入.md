#### 导出
登录数据库所在服务器
使用管理员身份运行`命令提示符`
执行命令
```
exp userName/password file=D:\BACKUP\yourdatabase.dmp buffer=100000 compress=N indexes=N direct=N rows=Y consistent=N log=D:\BACKUP\yourdatabase-log.log
```

#### 参考资料
[有关ORACLE数据库备份的总结](https://zhuanlan.zhihu.com/p/64206202)