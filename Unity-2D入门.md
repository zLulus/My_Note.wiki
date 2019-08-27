![1](https://user-images.githubusercontent.com/19277908/63741406-7ffc7300-c884-11e9-809a-ec848cc795cb.png)     

## 资源导入
菜单栏-Windows-Asset Store

## 本质
C#脚本中的对象(可访问级别)和Unity Inspector中是相互对应的，后端定义对象，前端绑定相关资源，后端操作     

## Debug
打日志   
```C#
Debug.Log("玩家撞到了树");
```
在Console窗口中查看     
Console窗口在Windows->General->Console中打开    

## Layer
不同的物体放入不同的层级，eg.人物、建筑物、npc等   
在检测碰撞等方面要用        

## 人物脚本
新建Scripts文件夹，新建Script   
写代码    
```C#
public class XXX : MonoBehaviour
{
    float speed = 5f;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        var moveX= Input.GetAxisRaw("Horizontal");  //水平方向移动: A=-1,D=1
        var moveY = Input.GetAxisRaw("Vertical");  //垂直方向移动: S=-1,W=1

        var position = transform.position;
        //Time.deltaTime:1帧的时间
        position.x = moveX * speed * Time.deltaTime;
        position.y = moveY * speed * Time.deltaTime;
        transform.position = position;
    }
}
```
在人物右边的Inspector中Add Component，加入Script     
中央上方箭头运行测试     

## 场景
右边Hierachy中右键`2D Object`，选择新建Tilemap，生成网格+Tilemap       
菜单栏-Windows-Tile Palette(调色板)    
然后铺地板    
#### tip
1.注意调整Tilemap的层级，调低(eg.-10)，否则会遮挡其他建筑物         
2.同样的物体，直接复制粘贴，修改某项属性后,点击`Apply`则全部复制体都应用   

## 对话框
#### npc
实际上是一组图片的动画叠加，将图片组拖动到Hierachy新建动画，并调整speed      
![11](https://user-images.githubusercontent.com/19277908/63763214-cb7a4580-c8b3-11e9-85d6-f1946bc3c930.png)     
#### 对话框前端组成
在目标物体（显示对话框的物体）下新建Canvas（画布，如果需要，调高Sort Order）   
Canvas下新建Image，确定对话框样式    
Image新建Text，输入文字，设置样式     
![12](https://user-images.githubusercontent.com/19277908/63764461-6411c500-c8b6-11e9-8dc0-730695ac9738.png)   
#### 按键触发对话框
玩家（发起触发者）按键设置脚本，确定在哪里发起触发     
目标物体（被触发者）设置脚本，写具体的触发逻辑（显示时间、显示文字等），是被调用方法   
    
## 音效播放
#### 背景音乐
Hierachy右键新建`Create Empty`，挂载`Audio Source`，并设置Source   
![5](https://user-images.githubusercontent.com/19277908/63749226-87c71200-c89a-11e9-9afa-1675eafd48fb.png)   
![6](https://user-images.githubusercontent.com/19277908/63749227-87c71200-c89a-11e9-886d-ade3852ed54d.png)   
#### 音效
在人物（播放音效触发的物体）上绑定脚本文件
在脚本文件中定义音效对象，设置好音效源     
```C#
public class PlayerController : MonoBehaviour
{
    public AudioClip testAudioClip;
}
```      
![8](https://user-images.githubusercontent.com/19277908/63750470-12a90c00-c89d-11e9-9ede-771944fa90e7.png)     
后台获得前端绑定的音效，并在采集物品/受到伤害/升级等方法中调用播放音效的统一方法        
![9](https://user-images.githubusercontent.com/19277908/63750579-3d936000-c89d-11e9-98d9-4517a64d468e.png)    
![10](https://user-images.githubusercontent.com/19277908/63750580-3d936000-c89d-11e9-9ac9-457881b026c6.png)     

## 血条
底层图片+满血条   
满血条图片根据一定比例水平填充，则没有填充的部分显示底层图片（空血条）      
![2](https://user-images.githubusercontent.com/19277908/63747484-ceb30880-c896-11e9-9e06-89b2174cedb6.png)    
后端修改fillAmount属性，并将脚本挂载给前端Image(类似WPF/winform)     
#### 基础脚本挂载
Hierachy右键新建`Create Empty`，然后挂载      
![3](https://user-images.githubusercontent.com/19277908/63748279-96142e80-c898-11e9-9b1c-fda090b67200.png)    
