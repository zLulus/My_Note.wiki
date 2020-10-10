效果如图    
![20201009_154551](https://user-images.githubusercontent.com/19277908/95557079-e02d8480-0a46-11eb-9e01-89ef84ba477e.gif)    

验证表单的关键是使用`ValidationRule`，官方资料:[ValidationRule 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.controls.validationrule?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)、[How to: Implement Binding Validation](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-implement-binding-validation?view=netframeworkdesktop-4.8&WT.mc_id=DT-MVP-5003010)   

#### 继承ValidationRule实现验证类
```C#
public class LengLimitValidationRule: ValidationRule
{
    public override ValidationResult Validate(object value, System.Globalization.CultureInfo cultureInfo)
    {
        string str = value as string;
        if (str != null)
        {
            if (!CanBeNull && str.Length == 0)
            {
                return new ValidationResult(false, CanNotBeNullMessage);
            }
            if (str.Length >= MinLength && str.Length <= MaxLength)
            {
                return ValidationResult.ValidResult;
            }
            if (str.Length > MaxLength)
            {
                return new ValidationResult(false, string.Format(MaxLengthMessage, MaxLength));
            }
            if (str.Length < MinLength)
            {
                return new ValidationResult(false, string.Format(MinLengthMessage, MinLength));
            }
        }
        else
        {
            if (CanBeNull)
            {
                return ValidationResult.ValidResult;
            }
            else
            {
                return new ValidationResult(false, CanNotBeNullMessage);
            }
        }
        return new ValidationResult(false, CanNotBeNullMessage);
    }
    public bool CanBeNull { get; set; }
    public long MinLength { get; set; }
    public long MaxLength { get; set; }
    public String MinLengthMessage { get; set; }
    public String MaxLengthMessage { get; set; }
    public String CanNotBeNullMessage { get; set; }
}
```

#### 为输入框添加验证
```xml
<Label Content="姓名"></Label>
<TextBox x:Name="nameTextBox" TextChanged="TextBox_TextChanged">
    <TextBox.Text>
        <Binding Path="Name" UpdateSourceTrigger="PropertyChanged" Mode="TwoWay">
            <Binding.ValidationRules>
                <validations:LengLimitValidationRule ValidatesOnTargetUpdated="True"
                                                     CanBeNull="False"
                                                     CanNotBeNullMessage="必须填写姓名"
                                                     MinLength="2"
                                                     MaxLength="20"
                                                     MinLengthMessage="最小长度为{0}"
                                                     MaxLengthMessage="最大长度为{0}"/>
            </Binding.ValidationRules>
        </Binding>
    </TextBox.Text>
</TextBox>
```

#### 监测输入行为，修改提交按钮可用性
```C#
private void TextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    ResetSubmitButton();
}

private void ResetSubmitButton()
{
    var b1 = Validation.GetHasError(nameTextBox);
    var b2 = Validation.GetHasError(ageTextBox);
    var b3 = Validation.GetHasError(remarkTextBox);

    submitButton.IsEnabled = !b1 && !b2 && !b3;
}
```
初始化的时候也要加上判断
```C#
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
    ResetSubmitButton();
}
```

#### 错误信息显示
```xml
<Style TargetType="TextBox">
    <Style.Triggers>
        <Trigger Property="Validation.HasError" Value="True">
            <Setter Property="ToolTip"
                    Value="{Binding RelativeSource={RelativeSource Self}, Path=(Validation.Errors)[0].ErrorContent}" />
        </Trigger>
    </Style.Triggers>
</Style>
```

#### 示例代码
[ValidationForm1](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/ValidationForms/ValidationForm1)

#### 参考资料
[ValidationRule 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.controls.validationrule?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)   
[How to: Implement Binding Validation](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-implement-binding-validation?view=netframeworkdesktop-4.8&WT.mc_id=DT-MVP-5003010)   
[How to disable a Button on TextBox ValidationErrors in WPF](https://www.wpfsharp.com/2012/02/03/how-to-disable-a-button-on-textbox-validationerrors-in-wpf/)     
[Accessing WPF control validation rules from code](https://stackoverflow.com/questions/4274322/accessing-wpf-control-validation-rules-from-code)         