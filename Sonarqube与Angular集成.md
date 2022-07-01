Sonarqube与Angular集成有两种方案：    
一种是使用`ng test`生成lcov.info文件后，通过SonarScanner CLI直接读取文件。   
一种是通过在angular项目中安装sonarqube的组件，将其集成在一起。    
下面会讲两种方法     

# 方法一：使用SonarScanner CLI
## 启动SonarQube Service
[下载SonarQube](https://www.sonarqube.org/downloads/)    
解压.zip文件   
在bin目录下，有不同系统的启动项，包括Windows，Mac和Linux的     
对于Windows系统来说，需要执行StartSonar.bat文件     
#### 注意
sonarqube需要JDK环境，这里是[它的支持情况](https://docs.sonarqube.org/latest/requirements/requirements/)    
我下载的是JDK 11    
接着访问http://localhost:9000/    
通过账号`admin`，密码`admin`进行登录，就可以进入系统    
![1-1](https://user-images.githubusercontent.com/19277908/176833167-26a86807-188e-44f2-b1d1-d01ebb37bcd3.png)    
之后选择手动创建一个项目     
![2](https://user-images.githubusercontent.com/19277908/176833174-2d6c4dfe-5a96-4a03-a7e5-7008a6c69f03.png)    
#### (可选择)创建Tokens
在右上角用户下拉框中选择My Account   
然后选择Security Tab页   
在这里可以管理Tokens    
![3](https://user-images.githubusercontent.com/19277908/176833177-9fc48236-c7f1-4563-9342-ce2659808680.png)    
[参考资料-Generating and Using Tokens](https://docs.sonarqube.org/latest/user-guide/user-token/)    
SonarQube可以通过账号密码访问，也可以通过Tokens，所以可以根据需求来确定是否创建Tokens    

## Angular项目
执行命令`ng test`
#### 注意
需要设置`coverage=true`
可以加在命令行中
```
ng test --codeCoverage=true
```
也可以加在angular.json文件中
```
"test": {
    "codeCoverage": true,
    ......
},
```
在成功以后，会创建一个新文件夹`coverage`，在里面有一个文件`lcov.info`，这就是我们需要的内容    

## 通过SonarScanner CLI解析lcov.info文件
[下载SonarScanner](https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/)     
解压.zip文件    
修改`conf`文件夹下的配置文件`sonar-scanner.properties`     
（1）sonar.projectBaseDir    
scanner的默认项目文件夹是当前文件夹的/src目录下，这里需要进行修改，所以要设置sonar.projectBaseDir    
sonar.projectBaseDir`支持相对路径和绝对路径`   
相对路径是从`bin`目录下进行计算     
路径需要注意，不能使用windows下的\，而必须使用/，[相关资料](https://stackoverflow.com/questions/58627772/java-lang-illegalstateexception-project-home-must-be-an-existing-directory)     
（2）需要设置lcov.info的文件路径：sonar.typescript.lcov.reportPaths    
```
sonar.typescript.lcov.reportPaths=coverage/lcov.info
```
（3）设置host，也就是sonarqube service的地址，http://localhost:9000    
```
sonar.host.url=http://localhost:9000
```
（4）设置账号密码，当然也可以直接在命令行中使用tokens     
```
sonar.login=admin
sonar.password=YourPassword
```
（5）设置目标项目      
```
sonar.projectKey=YourProjectKey
sonar.projectName=YourProjectName
```
(6)其他相关设置可以参阅：[Analysis Parameters](https://docs.sonarqube.org/latest/analysis/analysis-parameters/)       
最后会得到这样一个配置文件    
```
sonar.host.url=http://localhost:9000
sonar.login=admin
sonar.password=YourPassword
sonar.projectKey=YourProjectKey
sonar.projectName=YourProjectName
sonar.projectVersion=1.0
sonar.sourceEncoding=UTF-8
sonar.sources=src
sonar.exclusions=**/node_modules/**
sonar.tests=src
sonar.test.inclusions=**/*.spec.ts
sonar.typescript.lcov.reportPaths=coverage/lcov.info
sonar.projectBaseDir=../../src
```
接着进入bin目录下，执行命令
```
sonar-scanner 
```
或者
```
sonar-scanner -Dsonar.login=YourAuthenticationToken
```
这取决于你是使用token还是在sonar-scanner.properties文件中设置账号密码   
经过一段时间后，sonar-scanner已经完成工作，在http://localhost:9000 中已经生成了一次活动     
![4-1](https://user-images.githubusercontent.com/19277908/176833179-2028d7db-ffe1-49f1-8b1d-69c2258d286f.png)       
#### 参考资料
[SonarScanner CLI](https://docs.sonarcloud.io/advanced-setup/ci-based-analysis/sonarscanner-cli/)   
[SonarScanner](https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/)    
[sonar-scanner-cli sonarscanner.md](https://github.com/SonarSource/sonar-scanner-cli/blob/master/sonar-docs/analysis/scan/sonarscanner.md)    
[sonar-scanning-examples](https://github.com/SonarSource/sonar-scanning-examples)     

## 方法二：在angular项目中安装sonarqube的组件
安装karma-sonarqube-reporter
```
npm install -D karma-sonarqube-reporter
```
安装sonarqube-scanner
```
npm install -D sonarqube-scanner
```
在Angular项目的根目录创建sonar-project.properties文件（类似sonar-scanner.properties文件的作用）
```
sonar.host.url=http://localhost:9000
sonar.login=admin
sonar.password=admin
sonar.projectKey=test-app
sonar.projectName=test-app
sonar.projectVersion=1.0
sonar.sourceEncoding=UTF-8
sonar.sources=src
sonar.exclusions=**/node_modules/**
sonar.tests=src
sonar.test.inclusions=**/*.spec.ts
sonar.typescript.lcov.reportPaths=coverage/lcov.info
```
编辑`karma.conf`文件    
（1）添加plugins    
```
require('karma-sonarqube-reporter'),、
```
（2）添加reporters    
```
reporters:[‘progress’, ‘kjhtml’, ‘sonarqube’]
```
执行命令
```
npm run sonar-scanner
```
#### 参考资料
[Setting up SonarQube with Angular](https://medium.com/@anirudhramesh95/setting-up-sonarqube-with-angular-64be5b6f1ce4)   
[Angular code coverage with Sonarqube](https://medium.com/@learning.bikash/angular-code-coverage-with-sonarqube-d2283442080b)     