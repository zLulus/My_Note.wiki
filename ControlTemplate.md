#### ControlTemplate：外观定制
![2](https://user-images.githubusercontent.com/19277908/33600367-0158cbd8-d9e4-11e7-8e72-ebc483ebb737.png)   
```C#
<ContentPresenter Margin="{TemplateBinding Padding}"/>
```
ContentPresenter  保留原控件属性   
TemplateBinding Padding，即绑定每个CheckBox自己的Margin，更灵活   
![3](https://user-images.githubusercontent.com/19277908/33600368-01952c4a-d9e4-11e7-9690-55ff8738df40.png)   
效果：   
![4](https://user-images.githubusercontent.com/19277908/33600369-01d23eaa-d9e4-11e7-8a5c-71027a25957e.png)   

#### ControlTemplate中可以使用触发器   
![5](https://user-images.githubusercontent.com/19277908/33600433-301ba120-d9e4-11e7-84fc-016de324e7b2.png)   
stetter可以选择targetname，即一个控件的触发器可以修改另一个控件的属性   
![6](https://user-images.githubusercontent.com/19277908/33600434-312f7636-d9e4-11e7-8d93-bcce5976aff9.png)   
![7](https://user-images.githubusercontent.com/19277908/33600436-316dfe10-d9e4-11e7-84a8-650cb5c12111.png)   
brush一类画笔，需定义为对象才能使用  

#### 
用于外观定制   
```C#
<Window.Resources>
    <ControlTemplate x:Key="CheckBoxControlTemplate" TargetType="{x:Type CheckBox}">
        <Grid>
            <TextBlock x:Name="textBlock1" HorizontalAlignment="Left" Margin="116,39,0,0" TextWrapping="Wrap" Text="TextBlock" VerticalAlignment="Top"/>
            <ContentPresenter/>
        </Grid>
        <ControlTemplate.Triggers>
            <Trigger Property="IsChecked" Value="True">
                <Setter TargetName="textBlock1" Property="Text" Value="CheckBox is checked."></Setter>
            </Trigger>
            <Trigger Property="IsChecked" Value="False">
                <Setter TargetName="textBlock1" Property="Text" Value="CheckBox is not checked."></Setter>
            </Trigger>
        </ControlTemplate.Triggers>
    </ControlTemplate>
</Window.Resources>
<Grid>
    <CheckBox Template="{StaticResource CheckBoxControlTemplate}" x:Name="checkBox1" Content="CheckBox" HorizontalAlignment="Left" Margin="137,59,0,0" VerticalAlignment="Top"></CheckBox>
</Grid>
```
对非内置属性的修改，用模板   
用style识别不了textBlock1    
直接写CheckBox 的Triggers识别不了IsChecked    