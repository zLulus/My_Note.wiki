```C#
<!--浏览器-->
<cefSharpWPF:ChromiumWebBrowser Name="webBrowser"  Grid.Row="0" >
</cefSharpWPF:ChromiumWebBrowser>
```

```C#
webBrowser.FrameLoadEnd += OnBrowserFrameLoadEnd;

private void OnBrowserFrameLoadEnd(object sender, FrameLoadEndEventArgs args)
{
    if (args.Frame.IsMain)
    {
        args
            .Browser
            .MainFrame
            .ExecuteJavaScriptAsync(
            "document.body.style.overflow = 'hidden'");
    }
}
```