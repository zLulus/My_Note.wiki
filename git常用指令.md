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
[git rebase简介(基本篇)](https://blog.csdn.net/hudashi/article/details/7664631)    

#### fork相关步骤
在GitHub上面看上某个仓库，fork了它的当前版本（1.0）    
然后在自己的同名仓库中开始开发一些功能，并提交到了自己的仓库   
可以提交Pull Request给原仓库，等待作者合并   
之后原仓库产生了新的提交（比如，版本变为了1.1），需要从原仓库拉新代码到自己的仓库    
这一步需要把pull的目标从自己的仓库改为原仓库，比如使用小乌龟做如下修改    
![1](https://user-images.githubusercontent.com/19277908/58706625-275f2c00-83a2-11e9-92ea-08d6f813ed18.png)    

#### 无校验提交
带上--no-verify    
```
git commit --no-verify -m "修改"
```
参考资料：     
[git提交js文件报错](https://blog.csdn.net/qq_37185413/article/details/79583046)    
[ERROR on lint:eslint when commit the code into local repositary](https://stackoverflow.com/questions/52512569/error-on-linteslint-when-commit-the-code-into-local-repositary)      