[Grid](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.grid?WT.mc_id=DT-MVP-5003010)是一种布局，它将子级组织成行和列，这些行和列可以有成比例或绝对大小。 默认情况下，[Grid](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.grid?WT.mc_id=DT-MVP-5003010) 包含一行和一列。 此外， [Grid](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.maui.controls.grid?WT.mc_id=DT-MVP-5003010) 可用作包含其他子布局的父布局。
Grid的主要特点：   
灵活的行和列定义：可以通过指定行和列的数量以及它们的大小和比例来自由定义Grid的结构。   
自适应宽度和高度：可以根据需要动态调整单元格的大小。   
内边距和边框：可以为网格和单元格添加内边距和边框，以更好地控制它们的外观。     

下面的例子中，我完成了一个嵌套网格。最外部的网格为三行两列，中间层的网格为两行两列，最内层的网格为两行两列。
```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="50" />
        <RowDefinition Height="50" />
        <RowDefinition Height="100" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="Auto"/>
    </Grid.ColumnDefinitions>
    <Label Grid.Row="0" Grid.Column="0" Style="{StaticResource TitleLabel}" HorizontalOptions="Center" Text="Grid Demo (Row 0, Column 0)"></Label>
    <Label Grid.Row="1" Grid.Column="0" BackgroundColor="#FA8072" Text="Row 1, Column 0" />
    <Label Grid.Row="1" Grid.Column="1" BackgroundColor="#E9967A" Text="Row 1, Column 1" />
    <Label Grid.Row="2" Grid.Column="0" BackgroundColor="#FF6347" Text="Row 2, Column 0" />
    <Grid Grid.Row="2" Grid.Column="1">
        <Grid.RowDefinitions>
            <RowDefinition Height="50" />
            <RowDefinition Height="50" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="Auto"/>
        </Grid.ColumnDefinitions>
        <Label Grid.Row="0" Grid.Column="0" BackgroundColor="#FF4500" Text="Row 2, Column 1 (Row 0, Column 0)"></Label>
        <Label Grid.Row="0" Grid.Column="1" BackgroundColor="#FFD700" Text="Row 2, Column 1 (Row 0, Column 1)"></Label>
        <Label Grid.Row="1" Grid.Column="0" BackgroundColor="#FF8C00" Text="Row 2, Column 1 (Row 1, Column 0)"></Label>
        <Grid Grid.Row="1" Grid.Column="1" RowDefinitions="25,25" ColumnDefinitions="Auto,Auto">
            <Label Grid.Row="0" Grid.Column="0" BackgroundColor="#FFFACD" Text="(Row 0, Column 0)"></Label>
            <Label Grid.Row="0" Grid.Column="1" BackgroundColor="#FFE4B5" Text="(Row 0, Column 1)"></Label>
            <Label Grid.Row="1" Grid.Column="0" BackgroundColor="#EEE8AA" Text="(Row 1, Column 0)"></Label>
            <Label Grid.Row="1" Grid.Column="1" BackgroundColor="#F0E68C" Text="(Row 1, Column 1)"></Label>
        </Grid>
    </Grid>
</Grid>
```
效果如图：   
![3](https://user-images.githubusercontent.com/19277908/227690845-18176db1-ed71-40e5-aac9-b96b151f2b9a.png)    

我们可以为网格之间添加间距：
```xml
<Grid Grid.Row="2" Grid.Column="1" ColumnSpacing="10" RowSpacing="5">
...
</Grid>
```
效果如图：   
![4](https://user-images.githubusercontent.com/19277908/227691441-d74942bd-4d0b-4ab0-adae-89e3c2990450.png)

我们可以简化行和列的定义到一行代码：
```xml
<Grid Grid.Row="1" Grid.Column="1" RowDefinitions="25,25" ColumnDefinitions="Auto,Auto">
...
</Grid>
```
上面的`RowDefinitions="25,25" ColumnDefinitions="Auto,Auto"`完成了下面的定义：
```xml
<Grid.RowDefinitions>
    <RowDefinition Height="25" />
    <RowDefinition Height="25" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="Auto"/>
</Grid.ColumnDefinitions>
```

我们也可以通过C#代码完成Grid布局的定义：
```C#

```

#### 示例代码
[GridPage](https://github.com/zLulus/NotePractice/blob/dev3/MAUI/Maui.Demo/Maui.Demo/Pages/Layouts/GridPage.xaml)