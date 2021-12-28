WindowFromPoint() 不需要两个参数，它只需要一个，`POINT`类型的结构。   
你在 32 位代码中侥幸逃脱了，因为它以不同的方式传递参数，在 64 位模式下则不行，所以以下写法无效。      
```C#
[DllImport("user32.dll")]
public static extern IntPtr WindowFromPoint(int xPoint, int yPoint);
```
正确写法如下：    
Point=`System.Drawing.Point`      
```C#
[DllImport("user32.dll")]
public static extern IntPtr WindowFromPoint(System.Drawing.Point point);
```

#### 参考资料
[WindowFromPoint doesn't work correctly on 64bit .NET Framework](https://stackoverflow.com/questions/12949753/windowfrompoint-doesnt-work-correctly-on-64bit-net-framework)    
[WindowFromPoint function (winuser.h)](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-windowfrompoint)   
[Create pageWindowFromPoint (user32)](http://pinvoke.net/default.aspx/user32/WindowFromPoint.html)    