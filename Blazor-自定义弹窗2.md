在Blazor中，自定义弹窗通常涉及到创建一个可重用的组件，该组件可以在需要时动态显示和隐藏。下面是一个简单的Blazor自定义弹窗示例：

首先，我们创建一个名为CustomDialog2.razor的组件，该组件将作为我们的自定义弹窗。
```html
<!-- CustomDialog.razor -->  
@if (ShowDialog)  
{  
    <div class="custom-dialog-overlay" @onclick="HideDialog">  
        <div class="custom-dialog">  
            <h3>@DialogTitle</h3>  
            <p>@DialogContent</p>  
            <button class="btn btn-primary" @onclick="HideDialog">确定</button>  
        </div>  
    </div>  
}  
  
@code {  
    [Parameter]  
    public bool ShowDialog { get; set; }  
  
    [Parameter]  
    public string DialogTitle { get; set; }  
  
    [Parameter]  
    public string DialogContent { get; set; }  
  
    private void HideDialog()  
    {  
        ShowDialog = false;  
        // 触发一个事件，通知父组件弹窗已关闭  
        // OnDialogClosed?.InvokeAsync(null); // 如果需要的话  
    }  
  
    // // 如果需要回调，可以定义如下事件  
    // [Parameter]  
    // public EventCallback OnDialogClosed { get; set; }  
}
```

接下来，我们需要为弹窗添加一些样式。在wwwroot/css目录下创建一个名为CustomDialog2.css的文件，并添加以下样式：
```css
/* CustomDialog.css */  
.custom-dialog-overlay {  
    position: fixed;  
    top: 0;  
    left: 0;  
    right: 0;  
    bottom: 0;  
    background-color: rgba(0, 0, 0, 0.5);  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    z-index: 1000; /* 确保弹窗在最顶层 */  
}  
  
.custom-dialog {  
    background-color: #fff;  
    padding: 20px;  
    border-radius: 5px;  
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);  
}
```

现在，我们创建一个名为ShowCustomDialog2.razor的组件：
```html
@page "/"  
  
<h1>Blazor 自定义弹窗示例</h1>  
  
<button class="btn btn-primary" @onclick="ShowDialog">显示弹窗</button>  
  
<CustomDialog @ref="customDialogRef" ShowDialog="@showDialog" DialogTitle="标题" DialogContent="这是弹窗的内容" />  
  
@code {  
    private bool showDialog = false;  
    private CustomDialog customDialogRef;  
  
    private void ShowDialog()  
    {  
        showDialog = true;  
        // 如果需要的话，可以在这里做一些准备工作  
    }  
  
    // 如果弹窗有回调，可以在这里处理  
    // protected override async Task OnAfterRenderAsync(bool firstRender)  
    // {  
    //     if (firstRender)  
    //     {  
    //         customDialogRef.OnDialogClosed += async (e) =>  
    //         {  
    //             // 处理弹窗关闭后的逻辑  
    //         };  
    //     }  
    // }  
}
```

在ShowCustomDialog2.razor中引入CustomDialog2.css文件：
```html
<!-- wwwroot/index.html -->  
<head>  
    <!-- 其他 head 内容 -->  
    <link href="css/CustomDialog.css" rel="stylesheet" />  
</head>
```

在上面的代码中，我们有一个按钮，当点击按钮时，会触发ShowDialog方法，该方法将showDialog设置为true，从而触发CustomDialog组件的显示。当点击弹窗上的“确定”按钮时，HideDialog方法会被调用，将ShowDialog设置为false，弹窗就会消失。

注意，这个例子没有包含弹窗关闭时的回调处理。如果需要的话，可以在CustomDialog组件中添加一个EventCallback参数（如注释中所示），并在父组件中订阅这个事件。这样，当弹窗关闭时，父组件可以执行一些额外的逻辑。

#### 示例代码
