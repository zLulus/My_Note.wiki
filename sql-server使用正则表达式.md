#### 目标
为数据库创建一个正则表达式函数，供查询使用    
不建议使用函数，能查询到内存里面用代码解决的就用代码解决！！！   
这里的方法仅供参考     

#### 操作
1.新建sql server项目   
![1](https://user-images.githubusercontent.com/19277908/44075424-55e5e8be-9fcf-11e8-8f77-f48b7686499e.png)    
2.定义正则表达式的方法    
```C#
public class SqlFunction
{
    /// 是否匹配正则表达式
    /// </summary>
    /// <param name="input">输入的字符串</param>
    /// <param name="pattern">正则表达式</param>
    /// <param name="ignoreCase">是否忽略大小写</param>
    /// <returns></returns>
    [Microsoft.SqlServer.Server.SqlFunction]
    public static bool RegexMatch(string input, string pattern, bool ignoreCase)
    {
        bool isMatch = false;
        if (!string.IsNullOrEmpty(input) && !string.IsNullOrEmpty(pattern))
        {
            try
            {
                Match match = null;
                if (ignoreCase)
                    match = Regex.Match(input, pattern, RegexOptions.Multiline | RegexOptions.IgnoreCase | RegexOptions.Compiled);
                else
                    match = Regex.Match(input, pattern, RegexOptions.Multiline | RegexOptions.Compiled);

                if (match.Success)
                    isMatch = true;
            }
            catch { }
        }
        return isMatch;
    }

    /// 获取正则表达式分组中的字符
    /// </summary>
    /// <param name="input">输入的字符串</param>
    /// <param name="pattern">正则表达式</param>
    /// <param name="groupId">分组的位置</param>
    /// <param name="maxReturnLength">返回字符的最大长度</param>
    /// <returns></returns>
    [Microsoft.SqlServer.Server.SqlFunction]
    public static string GetRegexMatchGroups(string input, string pattern, int groupId, int maxReturnLength)
    {
        string strReturn = string.Empty;
        if (!string.IsNullOrEmpty(input) && !string.IsNullOrEmpty(pattern))
        {
            try
            {
                Match match = Regex.Match(input, pattern, RegexOptions.Multiline | RegexOptions.IgnoreCase | RegexOptions.Compiled);
                if (match.Success && (groupId < match.Groups.Count))
                {
                    strReturn = match.Groups[groupId].Value;
                    strReturn = (strReturn.Length <= maxReturnLength) ? strReturn : strReturn.Substring(0, maxReturnLength);
                }
            }
            catch
            {
                return string.Empty;
            }
        }
        return strReturn;
    }
}
```
3.配置数据库相关信息    
右键-属性，设置连接字符串，可以设置多个连接     
![2](https://user-images.githubusercontent.com/19277908/44075426-56212e92-9fcf-11e8-979a-169c06f0fac5.png)    
设置数据库版本   
![3](https://user-images.githubusercontent.com/19277908/44075427-5657fdf0-9fcf-11e8-806c-9117937178dc.png)     
4.右键，发布    
选择目标数据库即可   
![4](https://user-images.githubusercontent.com/19277908/44075429-5692c034-9fcf-11e8-8529-d990aeb29ab6.png)     

##### 使用
```sql
--注意N不能遗漏  
--注意sql里面的"true","false"对应1,0
where dbo.RegexMatch(table.property,N'"title":"[^"]*搜索内容[^"]*"',1)=1    
```

#### 注意事项
1.发布报错：执行 CREATE ASSEMBLY 时失败，因为该程序集是为公共语言用户时的不受支持的版本生成的    
SQL SERVER 2008R2 不支持.net4.0, 需要把项目改成.net3.5 部署成功了   

2.执行sql报错：禁止在 .NET Framework 中执行用户代码。启用 "clr enabled" 配置选项   
执行：
```sql
exec sp_configure 'show advanced options', '1';
go
reconfigure;
go
exec sp_configure 'clr enabled', '1'
go
reconfigure;
exec sp_configure 'show advanced options', '1';
go
```
参考资料：https://blog.csdn.net/heshengfen123/article/details/3597125

#### 参考资料
http://lmwlove.com/ac/ID808   
http://www.cnblogs.com/colder/p/3796864.html    
https://bbs.csdn.net/topics/390970199    

#### 其他——PATINDEX
```sql
where PATINDEX(N'%搜索内容%', table.property)>=1
```
这里是使用通配符匹配    
https://docs.microsoft.com/en-us/sql/t-sql/functions/patindex-transact-sql?view=sql-server-2017   
返回的是匹配的位置序号，不匹配返回0，判断序号>=1，即匹配     