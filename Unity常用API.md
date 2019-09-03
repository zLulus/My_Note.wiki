[链接](https://www.bilibili.com/video/av28779788/?p=120)    
![QQ图片20190903203833](https://user-images.githubusercontent.com/19277908/64174003-106c2200-ce48-11e9-93c4-d58723a6805e.png)    

## Component
[链接](https://www.bilibili.com/video/av28779788/?p=121)    
主要方法      
```C#
//查找自己的、父母的、后代的组件
public T GetComponent<T>();
public T GetComponentInChildren<T>([Internal.DefaultValue("false")] bool includeInactive);
public T[] GetComponentsInChildren<T>(bool includeInactive);
public T GetComponentInParent<T>();
public T[] GetComponentsInParent<T>(bool includeInactive);

//功能等于==，性能更佳
public bool CompareTag(string tag);   
```

## Transform
[链接](https://www.bilibili.com/video/av28779788/?p=122)     
存储并操控对象的位置、旋转、缩放比例     
场景中的每一个对象都有Transform       
Transform可以有一个父级，允许分层次应用位置、旋转和缩放    
提供查找（父、根、子-索引、名称）变换组件，改变位置、角度、大小的功能           
```C#
//物体相对于世界坐标系原点的位置/旋转
this.transform.position
this.transform.rotation
//物体相对于父物体轴心点的位置/旋转
this.transform.localPosition
this.transform.localRotation

//Inspector中Transform的Positon/Rotation/Scale都是Local

//物体相对于父物体缩放比例
this.transform.localScale
//物体与模型缩放比例=自身的缩放比例*父物体缩放比例（只读）
this.transform.lossyScale

//获得父物体变换组件
transform.parent
//获得根物体变换组件（最顶级）
transform.root

//设置父物体
//parent可以在前端绑定/后端创建
public void SetParent(Transform p); 
public void SetParent(Transform parent, bool worldPositionStays);

//移动
public void Translate(float x, float y, float z, [DefaultValue("Space.Self")] Space relativeTo);
//根据自身坐标系移动
transform.Translate(0, 0, 1);
//根据世界坐标系移动
transform.Translate(0, 0, 1, Space.World);

//旋转（类似移动）
public void Rotate(Vector3 eulers, [DefaultValue("Space.Self")] Space relativeTo);

//根据名称查找子物体变换组件
public Transform Find(string n);
transform.Find("子物体名称");
//不推荐使用
transform.Find("子物体名称/子物体的子物体名称/.....（写路径）");

//根据索引查找子物体
public Transform GetChild(int index);
public int GetChildCount();

//在层级未知的情况下查找子物体：递归

//解除当前对象的所有子对象与之的关系
public void DetachChildren();
//解除父级与之的关系
transform.SetParent(null);
```

## GameObject
[链接](https://www.bilibili.com/video/av28779788/?p=123)      


## Object

## Time