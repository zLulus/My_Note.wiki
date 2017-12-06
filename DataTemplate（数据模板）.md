DataTemplate作用是布局+数据绑定    
![1](https://user-images.githubusercontent.com/19277908/33650646-d7aec098-da9d-11e7-85cc-117e92d4d3ce.png)    

也可以不使用数据模板，使用表格控件中的"列"(DataGrid同)    
```C#
<ListView  Height="287" HorizontalAlignment="Left" Margin="62,12,0,0" Name="listView1" VerticalAlignment="Top" Width="331">
    <ListView.View>
        <GridView>
            <GridView.Columns>
                <GridViewColumn Header="姓名"  DisplayMemberBinding="{Binding Name}"/>
                <GridViewColumn Header="年龄" DisplayMemberBinding="{Binding Age}"/>
            </GridView.Columns>
        </GridView>
    </ListView.View>
</ListView>
```