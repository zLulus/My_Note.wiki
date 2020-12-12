效果如图   
![20201212_111240](https://user-images.githubusercontent.com/19277908/101971378-dbb26180-3c6b-11eb-947d-1a2146dc7605.gif)    

#### 关键代码
```xml
<ListBox Name="imageListBox" ItemsSource="{Binding }"
            Width="{Binding ElementName=listBoxShowImages,Path=Width,Mode=OneWay}" Loaded="imageListBox_Loaded">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <UniformGrid Columns="6"/>
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>
    <!--定制样式-->
    <ListBox.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Vertical">
                <TextBlock Margin="3" Text="{Binding Name}" Width="100"/>
                <Image Margin="3" Source="{Binding Path}" Width="100" Height="100"/>
            </StackPanel>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```
单行Item个数设置
```xml
<UniformGrid Columns="6"/>
```

#### 示例代码
[ListBoxShowImages](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ListBoxShowImages)