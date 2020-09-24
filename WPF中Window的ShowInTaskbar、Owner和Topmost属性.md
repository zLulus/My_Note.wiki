转载自[WPF中Window的ShowInTaskbar、Owner和Topmost属性](https://www.cnblogs.com/tommy-huang/p/5081852.html)

1. ShowInTaskbar：设置窗口是否在任务栏上有一席之位，默认为`true`，

当在父窗口上新开一个子窗口时，任务栏上就会出现两个窗口，所以当要实现

不管开启多少个窗口，在任务栏上都只显示一个窗口时，就需要将子窗口的`ShowInTaskbar设为false`；

**注意：

尽管这样会解决任务栏上出现多个窗口的情况，但有时却会出现严重的问题，因为没有设置子窗体的`Owner`属性，

导致有时`在切换窗体时，父窗体将子窗体覆盖，并且不能点击，造成假死`的极端不友好的情况，所以当使用ShowInTaskbar属性时，

一定不要忘记为子窗口设置`Owner`属性(就是设置子窗口的父窗口)。

参考：https://www.mgenware.com/blog/?p=1935#comment-4775

2.Topmost属性：设置窗口显示在最前。

Topmost保证窗体始终在最前面，很流氓。