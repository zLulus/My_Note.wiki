效果如图    
![1](https://user-images.githubusercontent.com/19277908/97399994-452f1880-1929-11eb-831f-ea932000f2b5.png)    

数据结构
```C#
public class DisplayViewModel
{
    public string Name { get; set; }
    public List<DisplayViewModel> Children { get; set; }
}
```

前端TreeView通过`ItemTemplate`为其子级设置样式
```xml
<TreeView x:Name="treeView">
    <TreeView.ItemTemplate>
        <HierarchicalDataTemplate ItemsSource="{Binding Children}">
            <StackPanel>
                <TextBlock VerticalAlignment="Center" FontSize="18" Text="{Binding Name}" Margin="2,0,0,0"></TextBlock>
            </StackPanel>
        </HierarchicalDataTemplate>
    </TreeView.ItemTemplate>
</TreeView>
```

设置数据源
```C#
List<DisplayViewModel> vm = new List<DisplayViewModel>();
DisplayViewModel oneData = new DisplayViewModel() { Name="1", Children=new List<DisplayViewModel>()};
oneData.Children.Add(new DisplayViewModel() { Name = "1-1", Children = new List<DisplayViewModel>()
    {
        new DisplayViewModel(){Name="1-1-1",Children=new List<DisplayViewModel>()}
    } 
});
oneData.Children.Add(new DisplayViewModel()
{
    Name = "1-2",
    Children = new List<DisplayViewModel>()
    {
        new DisplayViewModel(){Name="1-2-1",Children=new List<DisplayViewModel>()
            {
                new DisplayViewModel(){Name="1-2-1-2",Children=new List<DisplayViewModel>()}
            } 
        }
    }
});
vm.Add(oneData);
vm.Add(new DisplayViewModel() { Name = "2", Children = new List<DisplayViewModel>() });
treeView.ItemsSource = vm;
```

#### 示例代码
[示例代码](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/TreeViewBind)

#### 参考资料
[WPF下递归生成树形数据绑定到TreeView上](https://www.cnblogs.com/yeyunfei/p/5408931.html)
