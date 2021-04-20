TextBox在双向绑定的情况下，输入小数会出现很尴尬的情况
比如`0.`这样的字符串并不能被转换成小数，所以会被去掉`.`，变成`0`，所以没有办法正常的输入小数，只能通过粘贴板
通过`StringFormat`特性，可以很好的解决这个问题
```C#
<TextBox Height="50" Text="{Binding InputNumber,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged, StringFormat={}{0:N2}}"></TextBox>
```
效果如图


#### 示例代码
[TextBoxInputDecimal](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/TextBoxInputDecimal)

#### 参考资料