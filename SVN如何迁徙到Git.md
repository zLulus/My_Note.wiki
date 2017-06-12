Git源码管理火了很久了，不过一直没有体验过。因为团队一直用的都是SVN，各个功能都还不错，不过初识Git之后毅然决然来一波体验。由于一直都是采用SVN作为源码管理，转到Git不能从头开始吧~~下面就具体说说如何将SVN已有的项目工程迁徙到Git上面。
(PS:不要问我为什么要自己搭建Git服务器，而不用GitHub  =.=私有代码+木有钱 给不起每个月8美刀)

整个流程分为几个步骤：
(1)	安装Git客户端程序
(2)	将SVN上面的工程通过Git克隆到本地
(3)	在服务器上面搭建Git服务器 
(4)	将本地的项目提交到远程仓库
(5)	在VS里面打开项目，初尝效果

具体步骤
(1)安装Git程序
 
 (2)将SVN上面的工程通过Git克隆到本地
最开始在没有查证任何资料的情况下，以为是先将SVN的dump文件迁徙下来，不过卡在从远程服务器拷贝文件下来，后来索性不管了才发现原来这不是正宗解决办法
安装好Git客户端后，打开Git Bash Here
输入以下命令(该网址对应我们的SVN项目地址)
 ![1](https://user-images.githubusercontent.com/19277908/27032812-3e6f550c-4fa9-11e7-945b-f481b56f7ece.png)
如果本地没有SVN证书信息，会弹出以下对话框
 ![2](https://user-images.githubusercontent.com/19277908/27032813-3e9e41e6-4fa9-11e7-99f8-b9720b952a4e.png)
选择临时或者永久都OK
随后会弹出对话框 让我们输入SVN的账号名称及密码
完成后，项目从SVN拷贝到Git成功 
 ![3](https://user-images.githubusercontent.com/19277908/27032814-3ecede3c-4fa9-11e7-9a9c-ca38ace33b7d.png)

(3) 在服务器上面搭建Git服务器
由于Git本身就是为Liunx系统打造的，所以最好肯定是运行在Liunx系统上，不过我们广大的Windows服务器怎么搞？
这里选择Gitblit当然还有像GitLab等很多不错的Git服务器,这个就大家自行体验了
Gitblit下载地址: http://gitblit.com/
 ![4](https://user-images.githubusercontent.com/19277908/27032815-3ef9ce30-4fa9-11e7-94f6-4a5b84aba5b2.png)
至于怎么安装，就不在这里赘述，有很多不错的文章，丢个链接
http://blog.csdn.net/aoshilang2249/article/details/46851437
其中有几个问题需要注意下：
A 无需安装，解压即可使用，为了方便，我们一般会将这种直接安装为Windows服务，开机自起，方便
B　在设置文件中server.httpBindInterface 一项貌似只支持IP，不能写出Local host 
利益相关：我自己很扯蛋的将服务装在了本地电脑，每一次换网IP就会变，多多少少令人不爽。。
(4) 将本地的项目提交到远程仓库
首先应该在Git服务器上面创建空库
 ![5](https://user-images.githubusercontent.com/19277908/27032816-3f291eec-4fa9-11e7-8529-3c8a62597371.png)
创建完成后 将本地的仓库推送到服务器仓库

不过本地的仓库怎么知道要和谁关联？
所以首先输入命令 为本地仓库增加远程仓库，可以多次修改
 ![6](https://user-images.githubusercontent.com/19277908/27032817-3f54602a-4fa9-11e7-94df-3877c640ce09.png)
将本地的代码提交到远程
git push -u origin master
![7](https://user-images.githubusercontent.com/19277908/27032818-3f810652-4fa9-11e7-8457-a93ffebb8f06.png)
 
我们在Git服务器上面就可以看到从SVN上面迁徙过来的具体项目信息
(5)在VS里面打开项目，初尝效果
打开VS 从已有的Git服务器上面迁徙代码 我们选择克隆
 ![8](https://user-images.githubusercontent.com/19277908/27032819-3fb4b06a-4fa9-11e7-96f8-2793b21014d2.png)


完成后，打开代码
 ![9](https://user-images.githubusercontent.com/19277908/27032820-3fdeaf0a-4fa9-11e7-9ebb-1e1d113da0ff.png)

可以清晰的看到作者、修改等信息已经完整的从SVN迁徙到Git上面了
Git相比于SVN 优点更多，除了满足基本的项目管理，同时分支功能很方便，不过也相对复杂一点，不过网上有很多Liunx命令，相信遇到的问题都是可以解决滴~~



