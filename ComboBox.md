#### 绑定数据源 & 设置显示路径
```C#
<ComboBox ItemsSource="{Binding Fruits}" DisplayMemberPath="Name" />
```
数据源如下：
```C#
public class FruitViewModel: INotifyPropertyChanged
{
    private long id;
    public long Id
    {
        get { return id; }
        set
        {
            if (id != value)
            {
                id = value;
                NotifyPropertyChanged(nameof(Id));
            }
        }
    }

    private string name;

    public string Name
    {
        get { return name; }
        set
        {
            if (name != value)
            {
                name = value;
                NotifyPropertyChanged(nameof(Name));
            }
        }
    }

    #region INotifyPropertyChanged Members

    /// <summary>
    /// Need to implement this interface in order to get data binding
    /// to work properly.
    /// </summary>
    /// <param name="propertyName"></param>
    private void NotifyPropertyChanged(string propertyName)
    {
        if (PropertyChanged != null)
        {
            PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    #endregion
}
```
vm
```C#
public class UseComboBoxViewModel
{
    public ObservableCollection<FruitViewModel> Fruits { get; set; }
    public FruitViewModel SelectFruit { get; set; }
    public FruitViewModel SelectValueFruit { get; set; }
    public string SelectValueFruitName { get; set; }
}
```
后端设置数据源
```C#
UseComboBoxViewModel vm { get; set; }

vm = new UseComboBoxViewModel() { Fruits = new ObservableCollection<FruitViewModel>() };
vm.Fruits.Add(new FruitViewModel() { Id = 1, Name = "Apple" });
vm.Fruits.Add(new FruitViewModel() { Id = 2, Name = "Pear" });
vm.Fruits.Add(new FruitViewModel() { Id = 3, Name = "Banana" });
DataContext = vm;
```

#### 绑定SelectedItem获得选中项
将`SelectedItem`与数据源的`SelectFruit`双向绑定
```C#
<ComboBox SelectedItem="{Binding SelectFruit,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged}"></ComboBox>
```

#### SelectedValue和SelectedValuePath
在不设置`SelectedValuePath`时，SelectedValue和SelectedItem等效
```C#
<ComboBox SelectedValue="{Binding SelectValueFruit,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged}"></ComboBox>
```
设置`SelectedValuePath`，则`SelectedValue`的数据为该路径的数据
```C#
<ComboBox SelectedValuePath="Name" SelectedValue="{Binding SelectValueFruitName,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged}"></ComboBox>
```
以上代码中，SelectedValue绑定的是`Name`属性，而不再是`FruitViewModel`

#### 示例代码
[UseComboBox](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/UseComboBox)

#### 参考资料
[Step by Step WPF Data Binding with Comboboxes](https://www.codeproject.com/Articles/301678/Step-by-Step-WPF-Data-Binding-with-Comboboxes)   
[WPF之SelectedValue与SelectedValuePath](https://www.cnblogs.com/jiangyan219/articles/10921334.html)   
[ComboBox.SelectedItem 属性](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.forms.combobox.selecteditem?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)   
[ListControl.SelectedValue 属性](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.forms.listcontrol.selectedvalue?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)   