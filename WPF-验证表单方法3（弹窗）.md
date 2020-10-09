本文讲述，当弹窗样式固定，`表单与提交按钮不在同一个文件下时`，如何控制提交按钮是否可用    
比如[自定义内容的弹窗](https://github.com/zLulus/My_Note/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E5%86%85%E5%AE%B9%E7%9A%84%E5%BC%B9%E7%AA%97)就是这种情况   
此时，我们希望无论自定义内容是什么，它都可以控制弹窗Window的提交按钮    

效果如图    
![20201009_155750](https://user-images.githubusercontent.com/19277908/95559525-7e6f1980-0a4a-11eb-8795-f27119c0fee4.gif)   
这里的内容和弹窗是分隔开的   

该文章基于[WPF 验证表单方法1](https://github.com/zLulus/My_Note/wiki/WPF-%E9%AA%8C%E8%AF%81%E8%A1%A8%E5%8D%95%E6%96%B9%E6%B3%951)，在前文中讲述的内容不再赘述    

首先，在自定义内容UserControl中设置一个控制提交按钮的属性     
这里选择在ViewModel中添加`IsSubmitButtonEnable`属性    
```C#
private bool isSubmitButtonEnable;

public bool IsSubmitButtonEnable
{
    get { return isSubmitButtonEnable; }
    set
    {
        if (isSubmitButtonEnable != value)
        {
            isSubmitButtonEnable = value;
            NotifyPropertyChanged(nameof(IsSubmitButtonEnable));
        }
    }
}
```
然后在弹窗生成的时候，检测这个属性，如果存在，则绑定提交按的`IsEnabledProperty`   
```C#
Type t = control.DataContext.GetType();//获得该类的Type
var property = t.GetProperties().Where(x => x.Name == nameof(ViewModelWithValidation.IsSubmitButtonEnable)).FirstOrDefault();
if (property != null)
{
    btnOK.DataContext = control.DataContext;
    btnOK.SetBinding(Button.IsEnabledProperty, new Binding(nameof(ViewModelWithValidation.IsSubmitButtonEnable))
    {
        Mode = BindingMode.OneWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
    });
}
```
最后在自定义内容中通过检测输入框，更新这个属性即可   
```C#
private void TextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    vm.ValidationInputs(new List<DependencyObject>()
    {
        nameTextBox,
        ageTextBox,
        remarkTextBox
    });
}
```
这里没有贴出所有的代码，如果有不明白的地方，可以先看[WPF 验证表单方法1](https://github.com/zLulus/My_Note/wiki/WPF-%E9%AA%8C%E8%AF%81%E8%A1%A8%E5%8D%95%E6%96%B9%E6%B3%951)，也可以直接看[示例代码](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ValidationForms/ValidationForm3)   

#### 示例代码
[ValidationForm3](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ValidationForms/ValidationForm3)