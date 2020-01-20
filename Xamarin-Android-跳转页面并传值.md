基本看java的代码就ok，改下大小写

跳转页面
```C#
//打开新的activity
Intent intent = new Intent(this, typeof(TargetActivity));
intent.PutExtra("Parameter1", "xxx");
StartActivity(intent);
```

被跳转的页面
```C#
var Parameter1= Intent.GetStringExtra("Parameter1");
```

