![1](https://user-images.githubusercontent.com/19277908/63741406-7ffc7300-c884-11e9-809a-ec848cc795cb.png)     

## 资源导入
菜单栏-Windows-Asset Store

## Debug
打日志   
```C#
Debug.Log("玩家撞到了树");
```
在Console窗口中查看     
Console窗口在Windows->General->Console中打开    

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

## 音效播放

## 血条
底层图片+满血条   
满血条图片根据一定比例水平填充，则没有填充的部分显示底层图片（空血条）      
![2](https://user-images.githubusercontent.com/19277908/63747484-ceb30880-c896-11e9-9e06-89b2174cedb6.png)    
后端修改fillAmount属性，并将脚本挂载给前端Image(类似WPF/winform)     
#### 基础脚本挂载
Hierachy右键新建`Create Empty`，然后挂载      
![3](https://user-images.githubusercontent.com/19277908/63748279-96142e80-c898-11e9-9b1c-fda090b67200.png)    
