示例来自[How to disable a Button on TextBox ValidationErrors in WPF](https://www.wpfsharp.com/2012/02/03/how-to-disable-a-button-on-textbox-validationerrors-in-wpf/)    
效果如图   
![20201009_155524](https://user-images.githubusercontent.com/19277908/95557760-d8221480-0a47-11eb-8430-5e170d60130e.gif)    

#### 继承ValidationRule实现验证类
```C#
public class OverThirteenValidationRule : ValidationRule
{
    public override ValidationResult Validate(object value, System.Globalization.CultureInfo cultureInfo)
    {
        if (value != null)
        {
            int age = 0;
            try
            {
                age = Convert.ToInt32(value);
            }
            catch
            {
                return new ValidationResult(false, "You must be older than 13!");
            }

            if (age > 13)
                return ValidationResult.ValidResult;

        }
        return new ValidationResult(false, "You must be older than 13!");
    }
}
```

#### 通过MultiDataTrigger绑定提交按钮的IsEnabled属性
通过`Path`获得每个输入框的`Validation.HasError`值，当所有TextBox的HasError=false时，设置提交按钮可用   
```C#
<Button Content="Submit" Name="buttonSubmit">
    <Button.Style>
        <Style TargetType="{x:Type Button}">
            <Setter Property="IsEnabled" Value="false" />
            <Style.Triggers>
                <MultiDataTrigger>
                    <MultiDataTrigger.Conditions>
                        <Condition Binding="{Binding ElementName=TextBoxFirstName, Path=(Validation.HasError)}" Value="false" />
                        <Condition Binding="{Binding ElementName=TextBoxLastName, Path=(Validation.HasError)}" Value="false" />
                        <Condition Binding="{Binding ElementName=TextBoxAge, Path=(Validation.HasError)}" Value="false" />
                        <Condition Binding="{Binding ElementName=TextBoxPhone, Path=(Validation.HasError)}" Value="false" />
                    </MultiDataTrigger.Conditions>
                    <Setter Property="IsEnabled" Value="true" />
                </MultiDataTrigger>
            </Style.Triggers>
        </Style>
    </Button.Style>
</Button>
```

#### 显示提示信息
同样通过`Validation.Errors`的值判断是否显示提示信息，这里用了一个`Converter`（ToVisibility），判断错误信息个数是否为0，为0则不显示，不为0则显示    
显示内容为`(Validation.Errors)[0].ErrorContent`，即第一个错误内容，即如果有多个验证、有多个报错内容也只显示第一个   
```C#
<TextBlock Visibility="{Binding ElementName=TextBoxAge, Path=(Validation.Errors), Converter={StaticResource ToVisibility}}">>
    <TextBlock.Text>
        <MultiBinding StringFormat="Age - {0}">
            <Binding ElementName="TextBoxAge" Path="(Validation.Errors)[0].ErrorContent"/>
        </MultiBinding>
    </TextBlock.Text>
</TextBlock>
```

#### 示例代码
[ValidationRule 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.controls.validationrule?view=netcore-3.1&WT.mc_id=DT-MVP-5003010)   

#### 参考资料
[How to: Implement Binding Validation](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-implement-binding-validation?view=netframeworkdesktop-4.8&WT.mc_id=DT-MVP-5003010)   
[How to disable a Button on TextBox ValidationErrors in WPF](https://www.wpfsharp.com/2012/02/03/how-to-disable-a-button-on-textbox-validationerrors-in-wpf/)     
[Accessing WPF control validation rules from code](https://stackoverflow.com/questions/4274322/accessing-wpf-control-validation-rules-from-code)         