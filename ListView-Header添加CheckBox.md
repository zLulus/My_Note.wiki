效果如图     
![20210420_214049](https://user-images.githubusercontent.com/19277908/115406517-d8367480-a221-11eb-94c8-6b3e75ad142f.gif)    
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
[ListViewWithCheckBox](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ListViewWithCheckBox)

#### 参考资料
[WPF ListView Header Checkbox and MVVM Command](https://stackoverflow.com/questions/28546582/wpf-listview-header-checkbox-and-mvvm-command)