英文异常信息：
```
A Task's exception(s) were not observed either by Waiting on the Task or accessing its Exception property. As a result, the unobserved exception was rethrown by the finalizer thread.
```
如果创建了一个任务Task，并且从未调用过`task.Wait()`或尝试检索`Task<T>`的结果，      
那么当垃圾收集器收集该任务时，它会在完成期间拆除应用程序。       
有关详细信息，请参阅 MSDN 上有关 TPL 中的异常处理的页面[Exception handling (Task Parallel Library)](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/exception-handling-task-parallel-library?redirectedfrom=MSDN&WT.mc_id=DT-MVP-5003010)。
中文版[异常处理（任务并行库）](https://docs.microsoft.com/zh-cn/dotnet/standard/parallel-programming/exception-handling-task-parallel-library?redirectedfrom=MSDN&WT.mc_id=DT-MVP-5003010)    

这里最好的选择是通过`ContinueWith`“处理”异常。 可以编写为一个简单的扩展方法：    
```C#
public static void LogExceptions(this Task task)
{
    task.ContinueWith( t =>
    {
         var aggException = t.Exception.Flatten();
         foreach(var exception in aggException.InnerExceptions)
             LogException(exception);
    }, 
    TaskContinuationOptions.OnlyOnFaulted);
}
```
使用它：
```C#
Task.Factory.StartNew( () => 
   { 
       // Do your work...
   }).LogExceptions();
```
另外一种方式是订阅[TaskScheduler.UnobservedTaskException](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskscheduler.unobservedtaskexception?redirectedfrom=MSDN&view=net-6.0&WT.mc_id=DT-MVP-5003010)

#### 参考资料
[A Task's exception(s) were not observed either by Waiting on the Task or accessing its Exception property. As a result, the unobserved exception was](https://stackoverflow.com/questions/7883052/a-tasks-exceptions-were-not-observed-either-by-waiting-on-the-task-or-accessi)