### 根据某属性去重
使用第三方库:    
https://github.com/morelinq/MoreLINQ    
```
Install-Package morelinq -Version 3.0.0
```
```C#
data.DistinctBy(x=>x.Id)
```

### 实现left join
使用DefaultIfEmpty()，是left join   
没有DefaultIfEmpty()，是inner join    
```C#
var query2 = (
    from users in Repo.T_Benutzer
    from mappings in Repo.T_Benutzer_Benutzergruppen
        .Where(mapping => mapping.BEBG_BE == users.BE_ID).DefaultIfEmpty()
    from groups in Repo.T_Benutzergruppen
        .Where(gruppe => gruppe.ID == mappings.BEBG_BG).DefaultIfEmpty()
    select new
    {
         UserId = users.BE_ID
        ,UserName = users.BE_User
        ,UserGroupId = mappings.BEBG_BG
        ,GroupName = groups.Name
    }
);
```
#### 参考资料
https://stackoverflow.com/questions/19356439/left-join-in-linq-to-entities

## 代码段
```C#
from a in AQueryable
join b in BQueryable on a.BID equals b.ID into BItems
from bItem in BItems.DefaultIfEmpty()
where ...
select new { a , Count = b.Count(), SumSaleCount = b.Sum(x => x.SaleCount) };
```