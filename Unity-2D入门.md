![1](https://user-images.githubusercontent.com/19277908/63741406-7ffc7300-c884-11e9-809a-ec848cc795cb.png)     

## 资源导入
菜单栏-Windows-Asset Store

## 本质
C#脚本中的对象(可访问级别)和Unity Inspector中是相互对应的，后端定义对象，前端绑定相关资源，后端操作     
类似winform和WPF，和WPF更类似     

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

## 打包游戏
菜单栏File->Build Setting，设置好打包设置     
修改Scene     
选择平台等   
![13](https://user-images.githubusercontent.com/19277908/63765348-55c4a880-c8b8-11e9-9c58-c85742c82637.png)    
在Player Setting里面设置更多内容     
![14](https://user-images.githubusercontent.com/19277908/63765303-42b1d880-c8b8-11e9-9309-bea4086b4528.png)      
点击Build，选择文件夹，生成游戏     
![15](https://user-images.githubusercontent.com/19277908/63765461-92909f80-c8b8-11e9-85f5-5a03b2282fc9.png)     

## 包管理
Windows->Package Manager，进行包管理         
![16](https://user-images.githubusercontent.com/19277908/63766309-6e35c280-c8ba-11e9-9d94-5b4e00e90d43.png)    

## Layer
1.Layer：32层，逻辑层
2.Sorting Layer:渲染图层顺序
Order in Layer:每个图层下的渲染顺序

## 锚点
目标与锚点保持相对静止，eg.靠左上角，靠右下角等     
![16](https://user-images.githubusercontent.com/19277908/63922396-233fba80-ca34-11e9-84e0-84440564dafb.png)    

## 按钮
Image+Button组件(也可以直接新建Button)       
![17](https://user-images.githubusercontent.com/19277908/63922761-d4deeb80-ca34-11e9-9230-4a4b22801583.png)     
#### 按钮打开某界面（非跳转场景）
界面Image的显示与隐藏    
#### 按钮上的文字
在按钮的子组件中添加Text    

## 小技巧
#### 看层级
点击2D按钮切换     
![18](https://user-images.githubusercontent.com/19277908/63929182-86cfe500-ca40-11e9-99ca-5ad244167cb2.png)    
#### 旋转
在Scene中选中物品，按E并用鼠标左键旋转    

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
##### 解法1:Tilemap
右边Hierachy中右键`2D Object`，选择新建Tilemap，生成网格+Tilemap       
菜单栏-Windows-Tile Palette(调色板)    
然后铺地板    
#### tip
1.注意调整Tilemap的层级，调低(eg.-10)，否则会遮挡其他建筑物         
2.同样的物体，直接复制粘贴，修改某项属性后,点击`Apply`则全部复制体都应用   
#### 参考资料
[绘制场景](https://www.bilibili.com/watchlater/#/av53844852/p4)    
[丰富场景](https://www.bilibili.com/watchlater/#/av53844852/p5)    
#### 解法2:Sprite
右边Hierachy中右键`2D Object`，选择新建Sprite
设置属性Source(Sprite),并设置Sort Layer（层级）   
可以放多张图，也可以放一张图      
#### 解法3：Image
Canvas+Image，铺满整个Scene（按住Alt设置锚点为撑满父容器）       

## 不同的场景管理
在Project里面保存，拖拽到Hierachy中打开    
#### 不同场景之间的切换
[How to change scenes in 2D](https://www.reddit.com/r/Unity2D/comments/2isbp9/how_to_change_scenes_in_2d/)    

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
#### 参考资料
[npc对话框](https://www.bilibili.com/watchlater/#/av53844852/p19)    
    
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
#### 参考资料
[音效播放](https://www.bilibili.com/watchlater/#/av53844852/p18) 

## 血条
底层图片+满血条   
满血条图片根据一定比例水平填充，则没有填充的部分显示底层图片（空血条）      
![2](https://user-images.githubusercontent.com/19277908/63747484-ceb30880-c896-11e9-9e06-89b2174cedb6.png)    
后端修改fillAmount属性，并将脚本挂载给前端Image(类似WPF/winform)     
#### 基础脚本挂载
Hierachy右键新建`Create Empty`，然后挂载      
![3](https://user-images.githubusercontent.com/19277908/63748279-96142e80-c898-11e9-9b1c-fda090b67200.png)    
#### 参考资料
[血条显示](https://www.bilibili.com/watchlater/#/av53844852/p17)

## 跑酷类游戏
[unity小项目——天天酷跑基本制作](https://www.bilibili.com/video/av64034749/p1)  
这里指背景固定，人物从左到右跑酷的2D游戏
#### 无限地图制作
原理是人物位置不动，两张撑满游戏画面的图片从右到左移动，当第一张图片完全消失在屏幕中，清除第一张图片，在第二张图片的右边创建新的图片   
![20190828_111416](https://user-images.githubusercontent.com/19277908/63823089-222e6080-c942-11e9-891d-e72bc7ebd776.gif)     
预设几种图片，随机选择    
#### 人物
实际上是一个动画，多张图轮播    

## Unity 3D可以通过设置改为Unity 2D项目