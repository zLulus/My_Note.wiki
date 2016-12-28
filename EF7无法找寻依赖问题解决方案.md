现象:          
使用EF7的过程中,任何"dnx . XXX"的都会报错,提示"cannot resolve dependencies for target framework XXX".            
原因:        
项目所在目录不正确,dnx无法根据相对路径寻找引用.         
解决方案:          
 cd .\src             
 cd .\{项目名称}             
跳到正确目录即可         