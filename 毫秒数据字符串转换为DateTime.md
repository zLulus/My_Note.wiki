思路：取出毫秒结果，在1970年1月1日 00:00:00的基础上，加上毫秒数
```C#
string date = "/Date(1486363695453)/";
date = date.Replace("/Date(", "").Replace(")/", "");
double seconds=double.Parse(date);
var time= DateTime.Parse(DateTime.Now.ToString("1970-01-01 00:00:00")).AddMilliseconds(seconds);
```