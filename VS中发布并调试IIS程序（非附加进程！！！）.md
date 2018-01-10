筒子们，你们不觉得发布到IIS再附加进程太烦了么？？？看了看网上全是这种方法，这不科学！     
VS已经提供了更好的方式了，少年们！     

## 流程
1.打开你的IIS，创建一个站点    
示例中，我创建了一个端口号为5002的站点    
2.新建项目（MVC 6）     
.net framework or .net core均可       
3.右键属性，修改配置    
4.启动~    
下面来详述一下    

## 创建站点
这个没什么说的，大家都会    
![1](https://user-images.githubusercontent.com/19277908/34551976-62da3d74-f159-11e7-83be-52a88c2a55f6.png)   

## 新建项目
.net framework or .net core的项目均可，只是二者设置上略有不同      
#### .net core  
这里我选择的是"跑在.net framework下的core项目"     
![2](https://user-images.githubusercontent.com/19277908/34551977-633e779e-f159-11e7-8273-11932dc28c23.png)     
![3](https://user-images.githubusercontent.com/19277908/34551978-637cc7ce-f159-11e7-98d6-ac510267cff8.png)    
#### .net framework
![4](https://user-images.githubusercontent.com/19277908/34551980-63b4b5da-f159-11e7-852a-52b80d10870c.png)   
![5](https://user-images.githubusercontent.com/19277908/34551981-63ec5ff8-f159-11e7-9d65-fafd0e1c9c9b.png)     

## 修改配置
右键属性，进入调试栏   
新建一个配置，这里我取名"IIS"   
选项如下：   
启动选择为IIS    
设置应用URL为刚刚建立的5002端口    
![6](https://user-images.githubusercontent.com/19277908/34551982-644b77a4-f159-11e7-8316-534e1f2202f4.png)     
![7](https://user-images.githubusercontent.com/19277908/34551983-64aa6d36-f159-11e7-9295-914ba34c34e9.png)    

## 启动
在启动项中选择“IIS”这个配置       
![8](https://user-images.githubusercontent.com/19277908/34552003-8c00c27c-f159-11e7-8114-cc6fb68abbf8.png)      
然后你在5002站点的所有操作，都可以在VS中调试啦    

#### 感谢
感谢我的组织  https://github.com/microexs  对我的悉心栽培（才怪）     
感谢Lulus Young(https://github.com/snys98)    大人 OTZ     