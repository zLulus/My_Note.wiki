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
Unity场景中所有实体的基类(Hierarchy面板所有实体)     
#### 激活状态
激活状态：Unity Inspector中打勾/不打勾     
![QQ图片20190904105433](https://user-images.githubusercontent.com/19277908/64222469-b5761180-cebf-11e9-9459-7b9071f66be9.png)      
```C#
//物体实际的激活状态
gameObject.activeInHierarchy
//物体local的激活状态（只读），也是该物体打勾的直接状态
gameObject.activeSelf
eg.物体X1是物体X2的父级，X1是未激活状态，X2是激活状态
则X2的activeInHierarchy=false，activeSelf=true
同样适用于物体的各组件

//设置激活状态
public void SetActive(bool value);
```
![QQ图片20190904105448](https://user-images.githubusercontent.com/19277908/64222471-b5761180-cebf-11e9-9c51-d9258853cd42.png)    
![QQ图片20190904105505](https://user-images.githubusercontent.com/19277908/64222473-b60ea800-cebf-11e9-86e3-06f85a2abaec.png)     
```C#
//是否静态
gameObject.isStatic
//所在图层
gameObject.layer
```
![QQ图片20190904105706](https://user-images.githubusercontent.com/19277908/64222474-b6a73e80-cebf-11e9-851d-87ced5f5e723.png)      

## Object

## Time