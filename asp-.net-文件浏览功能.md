达到的目的是，发布站点后，在站点某个目录下的图片文件可以通过url访问（FTP）     
## 步骤
1、新建一个网站
注意，不要建立在需要较高访问权限的地方，不要建立空网站     
如果是需要较高访问权限的目录，而IIS本身账号的权限不足，则需要设置登录的账号，为拥有该目录访问权限的用户        
2、IIS发布     
3、进行配置修改      
可以不允许目录浏览，用户仍然可以通过uri路径访问     
![1](https://user-images.githubusercontent.com/19277908/51448563-6af5b980-1d62-11e9-96d7-8b811b77ad41.png)  
![2](https://user-images.githubusercontent.com/19277908/51448564-6af5b980-1d62-11e9-85bb-b4048a46c898.png)   
4、访问    
如果设置有域名，可以通过域名访问，有公网IP可以通过IP访问                   
对于照片的访问，根目录为发布网站的目录，往下直至找到照片     
例:     
发布网站的目录D:\PhotoServer     
照片目录D:\PhotoServer\publish\12.jpg      
访问 网址http://localhost:1001/publish/12.jpg      
## 其他
这样访问图片的速度不高，建议使用CDN实现这种资源的存储和访问         