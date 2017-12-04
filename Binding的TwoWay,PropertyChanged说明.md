```C#
<DataGridTextColumn Width="*" Header=" 组合规则名称 " Binding="{Binding ComRuleNameBinding,Mode=TwoWay,UpdateSourceTrigger =PropertyChanged}"/>    
```
Mode：vm ，界面之间的赋值关系       
UpdateSourceTrigger：更新的触发器，设置触发的时间     
PropertyChanged：当属性改变则触发（赋值）     