#### 举例
![1](https://user-images.githubusercontent.com/19277908/33599142-2f356bdc-d9e0-11e7-9f9b-f072b18aa9ae.png)   
不能共存   

#### 就近原则
1、“行内”覆盖“嵌入”，“嵌入”覆盖“外部”   
Style.xml   
```C#
<Window.Resources>   
    <Grid.Resources>   
….中间层
        <Button.Resources>   
        </Button.Resources>  
    </Grid.Resources> 
</Window.Resources>     
```

2、同级别遵循“就近”    