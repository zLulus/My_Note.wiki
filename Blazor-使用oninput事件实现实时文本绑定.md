在Blazor应用程序中，实时跟踪和更新UI元素的状态是一项常见的任务。尽管Blazor提供了`@bind`指令用于双向数据绑定，但在某些情况下，我们可能需要更细粒度的控制，这时可以使用原生的DOM事件，如`oninput`。

在本篇博客中，我们将展示如何在Blazor中使用`oninput`事件来实现一个简单的实时文本绑定示例。

首先，我们定义一个Blazor页面，其路由为`/oninputexample`，并启用预渲染模式以提高用户体验。
```
@page "/oninputexample"
@rendermode @(new InteractiveServerRenderMode(prerender: true))
```

接着，在页面上添加一个标题和文本输入框。我们使用`@oninput`事件来监听输入框的输入变化，并将输入的文本实时绑定到`TextValue`属性上。
```html
<h3>使用 oninput 的示例</h3>

<p>请输入一些文本：</p>
<input type="text" @oninput="OnInput" value="@TextValue" />

<p>你输入的文本是：@TextValue</p>
```

在`@code`块中，我们定义一个私有的字符串属性TextValue，用于存储用户输入的文本。初始时，我们将其设置为空字符串。
```C#
@code {  
    private string TextValue { get; set; } = string.Empty;  
    // ...  
}
```

然后，我们实现`OnInput`方法，该方法在输入框的`oninput`事件触发时被调用。通过`ChangeEventArgs`参数，我们可以获取到输入框的当前值，并将其转换为字符串后赋给TextValue。如果e.Value为null，我们则将其设置为空字符串，以确保TextValue始终有一个有效的值。
```C#
private void OnInput(ChangeEventArgs e)  
{  
    TextValue = e.Value?.ToString() ?? string.Empty;  
}
```

现在，当用户在输入框中输入文本时，`OnInput`方法会被实时调用，并更新TextValue的值。同时，由于我们在输入框上使用了`value="@TextValue"`，因此输入框的显示值也会实时更新为最新的TextValue值。这样，就实现了使用oninput事件进行实时文本绑定的功能。

![7](https://gist.github.com/assets/19277908/14a2b373-2c78-4a1c-8511-886a15c47383)

此示例展示了如何在Blazor中利用原生的DOM事件来实现实时数据绑定。虽然Blazor提供了更简洁的`@bind`指令，但在某些特殊场景下，使用原生事件可以为我们提供更多的灵活性和控制力。通过理解如何手动处理这些事件，我们可以更好地掌握Blazor的工作原理，并构建出更加复杂和高效的应用程序。

#### 示例代码
[OninputExample.razor](https://github.com/zLulus/NotePractice/blob/develop/Blazor/BlazorDemoApp/BlazorDemoApp/Components/Pages/OninputExample.razor)