达到的目的是，发布图片，url可以访问（FTP）
1、新建一个网站（不要建立在需要权限访问的地方，不要建立空网站）
2、IIS发布
3、进行配置修改
可以不允许目录浏览，用户仍然可以通过uri路径访问
![1](https://user-images.githubusercontent.com/19277908/51448563-6af5b980-1d62-11e9-96d7-8b811b77ad41.png)  
![2](https://user-images.githubusercontent.com/19277908/51448564-6af5b980-1d62-11e9-85bb-b4048a46c898.png)   
4、访问
如果设置有网址www，可以通过网址www访问
对于照片的访问，根目录为发布网站的目录，往下直至找到照片
例:
发布网站的目录D:\PhotoServer
照片目录D:\PhotoServer\publish\12.jpg
访问 网址http://localhost:1001/publish/12.jpg


注：发布到服务器之后，IP地址访问ok；域名无法访问，因为在IIS中设置的域名无效（像IP地址一样，需要购买）
