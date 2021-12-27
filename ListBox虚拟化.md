在ListBox加载大量数据的情况下，如果不进行虚拟化，内存将逐渐增大，长时间运行后将造成卡顿   
所以需要虚拟化     
写法    
```C#
<ListBox x:Name="listBox" VirtualizingStackPanel.VirtualizationMode="Recycling"  VirtualizingStackPanel.IsVirtualizing="True">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate >
            <VirtualizingStackPanel  Orientation="Vertical" />
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>
</ListBox>
```
`VirtualizationMode`包括`Recycling`和`Standard`    
```
Recycling：重复利用
Standard：创建和丢弃容器
```
测试：定时向ListBox加入数据
```C#
Timer timer;
int number = 1;
timer=new Timer();
timer.Interval = 1;
timer.Elapsed += AddData;
listBox.ItemsSource = new ObservableCollection<string>();
timer.Start();

private void AddData(object sender, ElapsedEventArgs e)
{
    listBox.Dispatcher.Invoke(() =>
    {
        number++;
        var dataContext = listBox.ItemsSource as ObservableCollection<string>;
        if (dataContext != null)
            dataContext.Add(number.ToString());
        if (listBox.Items.Count > 0)
        {
            listBox.ScrollIntoView(listBox.Items[listBox.Items.Count - 1]);
        }
        if (dataContext != null && dataContext.Count > 200)
        {
            dataContext.Clear();
        }

    });
}
```

#### 参考资料
[How to use UI virtualization with redefined ListBox templates](https://stackoverflow.com/questions/28354139/how-to-use-ui-virtualization-with-redefined-listbox-templates)    
[VirtualizationMode Enum](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.virtualizationmode?view=windowsdesktop-6.0&viewFallbackFrom=windowsdesktop-6.0%3FWT.mc_id%3DDT-MVP-5003010)   
[WPF 列表开启虚拟化的方式](https://www.cnblogs.com/kybs0/p/9083132.html)    

#### 示例代码
[VirtualizingListBox](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/VirtualizingListBox)
