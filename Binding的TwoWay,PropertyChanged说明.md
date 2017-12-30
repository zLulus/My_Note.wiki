```C#
<DataGridTextColumn Width="*" Header=" 组合规则名称 " Binding="{Binding ComRuleNameBinding,Mode=TwoWay,UpdateSourceTrigger =PropertyChanged}"/>    
```
#### Mode
Mode：vm ，界面之间的赋值关系     
OneWay:使用 OneWay 绑定时，每当源发生变化，数据就会从源流向目标      
OneTime: 绑定也会将数据从源发送到目标；但是，仅当启动了应用程序或 DataContext 发生更改时才会如此操作，因此，它不会侦听源中的更改通知     
OneWayToSource: 绑定会将数据从目标发送到源    
TwoWay: 绑定会将源数据发送到目标，但如果目标属性的值发生变化，则会将它们发回给源     
Default: binding的模式根据实际情况来定，如果是可编辑的就是TwoWay,只读的就是OneWay   

#### UpdateSourceTrigger
更新的触发器，设置触发的时间      
Explicit：源不会更新除非你手动来操作    
LostFocus：一旦目标控件失去焦点，源就会被更新    
PropertyChanged：一旦绑定的属性值改变，源会立即更新    
 