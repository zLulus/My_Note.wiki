习惯将页面和它对应的js,css文件放在一个文件夹下，将这些都放在Views文件夹下  
![3](https://user-images.githubusercontent.com/19277908/27187691-7067114a-521e-11e7-82bf-3711b9e3baf7.png)  
运行的时候发现找不到js和css文件  

因为在MVC中，是不建议直接去访问Views文件夹的  
我们建立的ASP.NET MVC程序在默认情况下会在Views目录下加了一个web.config文件  
访问Views目录下的所有的文件都会由System.Web.HttpNotFoundHandler来处理，所以如果要把js和css文件放到Views目录下的话，需要修改 Views/web.config文件  
![1](https://user-images.githubusercontent.com/19277908/27187689-70045b9a-521e-11e7-8eca-5660aa7ee3cb.png)  
![2](https://user-images.githubusercontent.com/19277908/27187690-703098b8-521e-11e7-8dad-7ed66d7b9e77.png)  