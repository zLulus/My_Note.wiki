```
ORA-00933: SQL command not properly ended
```
基于这个报错，网上有很多答案，包括：
1.在INSERT语句中使用了`JOIN`或者`ORDER BY`
2.在UPDATE语句中使用了`JOIN`
3.在DELETE语句中使用了`ORDER BY`
4.在SELECT语句中使用了`UNION`或`UNION ALL`，并且在非结尾的地方使用了`ORDER BY`
5.在SELECT语句表之间忘记了逗号`,`
6.在Oracle 8i中使用`INNER JOIN`或类似的关键词（这些是在Oracle 9i中实现的）
7.遗漏逗号，遗漏括号，子语句使用错误
...
比较好的博客有[How To Resolve ORA-00933 SQL Command Not Properly Ended](https://www.databasestar.com/ora-00933/)    



