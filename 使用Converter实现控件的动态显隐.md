效果如图：    
![20200618_153619](https://user-images.githubusercontent.com/19277908/84992264-429e0480-b17a-11ea-9fcf-7ad035ec7358.gif)   

根据下拉框fieldTypeComboBox，控制其他控件的显隐    

关键代码
```C#
<ComboBox Grid.Column="1" Grid.Row="2" DataContext="{Binding FieldTypeEnumInfos}" ItemsSource="{Binding }" Name="fieldTypeComboBox" DisplayMemberPath="Description" SelectedValuePath="Value"></ComboBox>
<CheckBox Grid.Column="1" Grid.Row="3" IsChecked="{Binding IsUniqueKey,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged}" Visibility="{Binding SelectedItem,ElementName=fieldTypeComboBox,Converter={StaticResource EditFieldVisibilityConverter},ConverterParameter=IsUniqueKey}"></CheckBox>
```

#### 示例代码
[Converters](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/Converters/ForForm)    