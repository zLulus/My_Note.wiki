脚本是附加在游戏物体上用于定义游戏对象行为的指令代码    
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

## 脚本生命周期
Unity脚本从唤醒到销毁的过程     
消息（必然事件）：当满足某条件Unity引擎自动调用的函数     
#### 初始阶段

## 调试