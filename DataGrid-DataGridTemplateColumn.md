设置单元格的样式
```C#
<DataGrid.Columns>
    <DataGridTextColumn Header="检测项目" Binding="{Binding ItemName}" Width="*" />
    <DataGridTemplateColumn Header="详细"   Width="80" >
        <DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <Button  VerticalAlignment="Stretch"  Style="{StaticResource NewDialogBtStyleG}" Height="{Binding ElementName=GridTest,Path=RowHeight}" Click="ItemClick" ></Button>
            </DataTemplate>
        </DataGridTemplateColumn.CellTemplate>
    </DataGridTemplateColumn>
</DataGrid.Columns>
```
效果：   
![1](https://user-images.githubusercontent.com/19277908/33597247-c139e8f2-d9d9-11e7-9c83-e74d30af7e92.png)   
  