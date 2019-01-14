## 思路
1、手机连电脑wifi，设置代理，走过电脑的代理拦截  

2、电脑与手机连接同一个局域网，手机设置代理  

3、装个模拟器，用电脑模拟器抓包  

4、从路由器抓包  

## 补充：数字证书
https请求需要安装数字证书，使用fiddler，下载软件提供的数字证书，在手机上安装
### 概念
数字证书就是互联网通讯中标志通讯各方身份信息的一串数字，提供了一种在Internet上验证通信实体身份的方式，数字证书不是数字身份证，而是身份认证机构盖在数字身份证上的一个章或印（或者说加在数字身份证上的一个签名）。它是由权威机构——CA机构，又称为证书授权（Certificate Authority）中心发行的，人们可以在网上用它来识别对方的身份。    

### 手机-下载并安装Fiddler的数字证书
打开Fiddler，在菜单栏中选择Tool-Options-HTTPS   
找到Actions下拉框，Export Root Certificate To Desktop   
![qq 20171019090537](https://user-images.githubusercontent.com/19277908/31749529-180a7568-b4ad-11e7-8b75-b5e60464e1c0.png)
将桌面的.cer导入手机，并在手机设置里面添加数字证书   
![1](https://user-images.githubusercontent.com/19277908/39230920-dbf5d524-4857-11e8-81a8-54405e72f23b.jpg)     
也可以查询电脑的ip，在手机浏览器中打开 IP:端口号(8888)，下载证书并安装     

### 手机抓包-Fiddler的相关设置
![2](https://user-images.githubusercontent.com/19277908/31749528-17d94150-b4ad-11e7-89bc-57a063d713e1.png)
#### 手机连接电脑的wifi-设置代理
IP为连接电脑的IP    
![1](https://user-images.githubusercontent.com/19277908/39281797-02948e16-48f6-11e8-824a-9d9ebcb80496.png)     