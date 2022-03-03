```C#
public static void Run()
{
    //跟踪侦听
    System.Diagnostics.Trace.Listeners.Add(new TextWriterTraceListener(System.Console.Out));

    TraceMessage("First");
    TraceMessage("Second");
    TraceMessage("Third");
}

public static void TraceMessage(string? message = null,
    //获取方法调用方的方法或属性名称
    [CallerMemberName] string? memberName = "",
    //获取包含调用方的源文件的完整路径
    [CallerFilePath] string? sourceFilePath = "",
    //获取源文件中调用方法的行号
    [CallerLineNumber] int sourceLineNumber = 0)
{
    Trace.WriteLine("message: " + message);
    Trace.WriteLine("member name: " + memberName);
    Trace.WriteLine("source file path: " + sourceFilePath);
    Trace.WriteLine("source line number: " + sourceLineNumber);
}
```

#### 参考资料
[CallerFilePathAttribute 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.runtime.compilerservices.callerfilepathattribute?view=net-6.0&WT.mc_id=DT-MVP-5003010)
[CallerLineNumberAttribute 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.runtime.compilerservices.callerlinenumberattribute?view=net-6.0&WT.mc_id=DT-MVP-5003010)
[CallerMemberNameAttribute 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.runtime.compilerservices.callermembernameattribute?view=net-6.0&WT.mc_id=DT-MVP-5003010)