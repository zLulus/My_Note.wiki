效果如图
![2](https://user-images.githubusercontent.com/19277908/152907443-2513e385-1f36-4d93-90a1-e7df1e3592fb.gif)

#### 引用
```
IACore.dll
IALoader.dll
IAWinFX.dll
Microsoft.Ink.Analysis.dll
Microsoft.Ink.dll
System.Windows.Interactivity.dll
```
#### 关键代码
通过RecognizeCommand获得StrokeCollection，笔画集合
```xml
<InkCanvas x:Name="inkCanvas" Background="Transparent">
    <i:Interaction.Triggers>
        <i:EventTrigger EventName="StrokeCollected">
            <i:InvokeCommandAction Command="{Binding RecognizeCommand}" CommandParameter="{Binding Strokes, ElementName=inkCanvas}" />
        </i:EventTrigger>
    </i:Interaction.Triggers>
    <InkCanvas.DefaultDrawingAttributes>
        <DrawingAttributes>
            <DrawingAttributes.Width>8</DrawingAttributes.Width>
            <DrawingAttributes.Height>8</DrawingAttributes.Height>
            <DrawingAttributes.Color>#707070</DrawingAttributes.Color>
            <DrawingAttributes.StylusTip>Rectangle</DrawingAttributes.StylusTip>
            <DrawingAttributes.FitToCurve>True</DrawingAttributes.FitToCurve>
        </DrawingAttributes>
    </InkCanvas.DefaultDrawingAttributes>
</InkCanvas>
```
使用InkAnalyzer得到预测多个结果
```C#
Stroke stroke = GetCombinedStore(strokes);

using (InkAnalyzer analyzer = new InkAnalyzer())
{
    analyzer.AddStroke(stroke, ChsLanguageId);
    analyzer.SetStrokeType(stroke, StrokeType.Writing);

    AnalysisStatus status = analyzer.Analyze();

    if (status.Successful)
    {
        foreach (string item in analyzer.GetAlternates().OfType<AnalysisAlternate>().Select(x => x.RecognizedString).ToArray())
            if (Alternates.Count < MAX_Alternates_COUNT)
                Alternates.Add(new AlternateViewModel(this,item));
    }
}
```

#### 示例代码
[HandwritingDemo](https://github.com/zLulus/NotePractice/tree/dev3/WPF/HandwritingDemo)

#### 参考资料
官方资料   
[Get Started with Ink in WPF](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/advanced/getting-started-with-ink?view=netframeworkdesktop-4.8&WT.mc_id=DT-MVP-5003010)    
[Handwriting Recognition](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms754080(v=vs.100)?redirectedfrom=MSDN&WT.mc_id=DT-MVP-5003010)   
引用问题    
[WPF Handwriting .NET 4.5 Windows 8: Missing IAWinFX.dll and others](https://stackoverflow.com/questions/27502373/wpf-handwriting-net-4-5-windows-8-missing-iawinfx-dll-and-others/30516175#30516175)    
 