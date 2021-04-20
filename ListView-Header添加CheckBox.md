效果如图

关键代码
```xml
<ListView>
    <ListView.View>
        <GridView>
            <GridViewColumn>
                <GridViewColumn.HeaderTemplate>
                    <DataTemplate>
                        <CheckBox/>
                    </DataTemplate>
                </GridViewColumn.HeaderTemplate>
            </GridViewColumn>
        </GridView>
    </ListView.View>
</ListView>
```

#### 示例代码
[]()

#### 参考资料
[WPF ListView Header Checkbox and MVVM Command](https://stackoverflow.com/questions/28546582/wpf-listview-header-checkbox-and-mvvm-command)