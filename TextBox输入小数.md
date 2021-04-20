TextBox在双向绑定的情况下，输入小数会出现很尴尬的情况    
比如`0.`这样的字符串并不能被转换成小数，所以会被去掉`.`，变成`0`，所以没有办法正常的输入小数，只能通过粘贴板    
通过`StringFormat`特性，可以很好的解决这个问题     
（当然重新写控件是更灵活的方式，但是我是个懒人）
```C#
<TextBox Height="50" Text="{Binding InputNumber,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged, StringFormat={}{0:N2}}"></TextBox>
```
效果如图    
![20210420_213732](https://user-images.githubusercontent.com/19277908/115406344-a9200300-a221-11eb-8b96-daf365b1bba8.gif)     

#### 示例代码
[TextBoxInputDecimal](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/TextBoxInputDecimal)

#### 参考资料
[wpf converters with different decimal number](https://stackoverflow.com/questions/18964518/wpf-converters-with-different-decimal-number)