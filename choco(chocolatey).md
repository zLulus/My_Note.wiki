#### 简介
Windows的包管理器，软件管理自动化    
[官网](https://chocolatey.org/)    

#### 安装
cmd    
```cmd
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
powershell   
运行Get-ExecutionPolicy，运行下面的命令   
```cmd
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
[install指南](https://chocolatey.org/install)

#### 使用
以docker为例，在官网搜索"docker"，[搜索结果](https://chocolatey.org/search?q=docker)如下    
![1](https://user-images.githubusercontent.com/19277908/58682874-bc8e0080-8361-11e9-86bf-ece003313561.png)   
选择合适的包，在powershell中执行右侧的命令行进行安装   
这里选择docker本体和docker的一个管理器kitematic   
```cmd
choco install docker-desktop
choco install docker-kitematic
```
包以默认配置进行安装    
不建议同时安装多个包，参考手动安装（windows会提示安装完X之后再安装X2）   

#### 配置软件
有些软件安装的时候需要输入一些内容，比如安装MongoDB，需要配置账号密码    
但实际在使用choco安装MongoDB的时候没有做这一操作，需要查看MongoDB官方文档，进行操作    