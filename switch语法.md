一般使用
```C#
return a switch
{
    100 => 10,
    _ => 99,
};
```
```C#
return tag switch
{
    TagEnum.First => 1,
    TagEnum.Two => 2,
    TagEnum.Three => 3,
    _ => 0
};
```
使用属性
```C#
return tagObject switch
{
    { Tag1: TagEnum.First } => 1,
    { Tag1: TagEnum.Two } => 2,
    { Tag1: TagEnum.Three } => 3,
    _ => 0
};
```
使用位置
```C#
return tagObject switch
{
    var (x, y) when x == TagEnum.First && y == TagEnum.Two
        => 3,
    _ => 0
};
```

#### 示例代码
[SwitchTestDemo](https://github.com/zLulus/NotePractice/blob/dev3/Console/DotNet6/DotNet6.CodeLibrary/SwitchTest/SwitchTestDemo.cs)