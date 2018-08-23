#### 回滚到某一版本
```
git checkout version
```
回滚到某版本，并删除之后的提交
```
git reset --hard commitid
git push -f origin 分支名
```

#### 撤销本地commit
```
git reset --hard commit_id 
```

#### 保留本地修改，到达目标版本
rebase会把你所有本地的commit叠加到你选定的版本之后    
参考资料：    
https://blog.csdn.net/hudashi/article/details/7664631   