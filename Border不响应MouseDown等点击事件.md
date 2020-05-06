Border默认透明，不响应MouseDown等事件  
点击会从透明的Border穿过到下一个控件=.=（所以和ZIndex无关）    
设置`Background`才能“点击”成功，响应MouseDown事件    

![20200506_085201](https://user-images.githubusercontent.com/19277908/81129579-5e0cd180-8f77-11ea-827a-da5b4c44d3b8.gif)   

同理可推导，有时候需要设置容器背景为“白色”，有时候需要设置为“透明”（Transparent），看需求    

#### 示例代码
[Borders](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/Borders)

