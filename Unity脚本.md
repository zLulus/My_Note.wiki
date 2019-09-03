脚本是附加在游戏物体上用于定义游戏对象行为的指令代码    
unity脚本在执行时是单线程的     
Unity支持三种高级编程语言：C#/JavaScript          
## 语法结构
```C#
using UnityEngine;
using 其他命名空间;

public class 类名 : MonoBehaviour
{
    void 方法名()
    {
        Debug.Log("调试显示信息");
    }
}
```
`文件名和类名必须一致`     
`写好的脚本必须附加在物体上才执行`，物体会创建一个这个脚本的类对象      
附加到游戏物体的脚本类必须从MonoBehaviour类继承   

## Unity模板脚本
C:\Program Files\Unity\Editor\Data\Resources\ScriptTemplates     
可以进行编辑      
比如 81-C# Script-NewBehaviourScript.cs.txt
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class #SCRIPTNAME# : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        #NOTRIM#
    }

    // Update is called once per frame
    void Update()
    {
        #NOTRIM#
    }
}
```

## 脚本与Unity编辑器
1.脚本里面的public变量会显示在编辑器里面      
![1](https://user-images.githubusercontent.com/19277908/64014981-08904300-cb13-11e9-9caf-b7bcf035a2ed.png)    
![2](https://user-images.githubusercontent.com/19277908/64014982-08904300-cb13-11e9-9c28-ffdc38604431.png)    
tips：在类文件中设置Test=100;在Unity编辑器中设置Test=200,最终得到Test=200     
因为Test是对象的字段，在Unity编辑器中操作的是对象        
2.脚本中的private变量，可以通过[SerializeField]可以被Unity编辑器访问     
即该变量希望被Unity编辑器访问，不希望被其他类访问          
![6](https://user-images.githubusercontent.com/19277908/64015455-201bfb80-cb14-11e9-9b00-07109a717003.png)    
![7](https://user-images.githubusercontent.com/19277908/64015458-201bfb80-cb14-11e9-8bcc-1781367ebeed.png)    
3.希望脚本中的public变量不被编辑器访问      
使用[HideInInspector]特性     
4.希望给变量加范围
```C#
[Range(0,120)]
public int Test4;
```

## 规范
1.编辑器不区分首字母大小写，在编辑器中不显示属性            
不建议使用私有字段和属性结合的方式写，直接写字段           
2.不能在子线程中访问主线程成员->构造函数中不能访问Unity提供的功能->在脚本中通常不写构造函数        
而且Unity会调用两次构造函数，不符合预期    

## 脚本生命周期
[链接](https://www.bilibili.com/video/av28779788/?p=115)
Unity脚本从唤醒到销毁的过程     
消息/必然事件：当满足某条件Unity引擎自动调用的函数     
生命周期=消息/必然事件     
#### 初始阶段
初始化，用Awake和Start代替构造函数      
1.Awake 唤醒
当物体载入时立即调用1次，常用于在游戏开始前进行初始化     
创建时机：游戏物体创建->立即执行Awake（早于Start）   
禁用物体时，不执行Awake；不禁用物体，禁用脚本时，会执行Awake
可以判断当满足某条件时启动当前脚本
```C#
//关系是否启动该脚本，是否执行Start和OnEnable    
this.enabled = true;
```
2.Start
物体载入且脚本对象启用时被调用1次，常用于数据或者游戏逻辑初始化        
创建时机：游戏物体创建->脚本启动->执行Start
禁用物体时，不执行Start；不禁用物体，禁用脚本时，不执行Start
tips:
a.先执行Awake再执行Start      
在所有物体的Awake执行完成后，再执行所有物体的Start     
->初始化游戏数据，可以通过Awake和Start方法来区分先后顺序    
b.仅初始化的时候执行一次，脚本从禁用到启动不再执行Awake和Start  
3.OnEnable
每当脚本对象启用时执行         
#### 物理阶段


## 调试