## 需求
删除指定目录下的日志文件，有且只删除30天及以前的日志文件，30天内的日志文件予以保留     
有多台`Lunux`服务器均要执行此任务     

## 拆分需求
#### 删除执行时间范围的日志    
查询关键词：linux delete files older than   
找到资料：[How to Delete Files Older than 30 days in Linux](https://tecadmin.net/delete-files-older-x-days/)   
稍作修改，得到命令
```cmd
find folderName -type f -mtime +30 -delete
```
#### 循环文件夹执行此操作
查询关键词：linux loop command  
找到资料：[How to make a for loop in command line?](https://unix.stackexchange.com/questions/377979/how-to-make-a-for-loop-in-command-line)    
得到命令：
```cmd
for dir in yourSumFolder/*; do (find "$dir" -type f -mtime +30 -delete); done
```
这里的`yourSumFolder`是上面的命令`folderName`的父级目录，这句话的意思是，循环yourSumFolder下面的所有子目录，执行`find "$dir" -type f -mtime +30 -delete`操作
#### 远程访问服务器

#### 远程访问并执行多个命令

## 思路延展
定时执行