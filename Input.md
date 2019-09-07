Input：包装了输入功能的类，可以读取输入管理器中设置的按键，以及访问移动设备的多点触控或加速感应数据        
建议在Update()中监控用户的输入     
#### 获得键盘输入
```C#
//button:0-左键，1-右键，2-中键

//指定的鼠标按钮被按下时返回true
public static bool GetMouseButton(int button);
//用户按下指定鼠标按钮的第一帧返回true
public static bool GetMouseButtonDown(int button);
//用户释放指定鼠标按钮的第一帧返回true
public static bool GetMouseButtonUp(int button);

//eg.
bool result= Input.GetMouseButton(0);
```