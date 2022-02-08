效果如图
![3](https://user-images.githubusercontent.com/19277908/152936267-0d0308b9-9fe1-41ef-b54f-e760a8dfe78e.gif)

#### 关键代码
```xml
<InkCanvas x:Name="inkCanvas" />
```
```C#
//设置绘画信息
inkCanvas.InkPresenter.InputDeviceTypes = Windows.UI.Core.CoreInputDeviceTypes.Mouse | Windows.UI.Core.CoreInputDeviceTypes.Pen | Windows.UI.Core.CoreInputDeviceTypes.Touch;
InkDrawingAttributes inkDrawingAttributes = inkCanvas.InkPresenter.CopyDefaultDrawingAttributes();
inkDrawingAttributes.Size = new Size(8, 8);
inkDrawingAttributes.Color = Windows.UI.Color.FromArgb(255, 112, 112, 112);
inkDrawingAttributes.FitToCurve = true;
inkDrawingAttributes.PenTip = PenTipShape.Rectangle;
inkCanvas.InkPresenter.UpdateDefaultDrawingAttributes(inkDrawingAttributes);
```
```C#
InkRecognizerContainer inkRecognizerContainer = new InkRecognizerContainer();
IReadOnlyList<InkRecognizer> recognizers = inkRecognizerContainer.GetRecognizers();
InkRecognizer recognizer = recognizers.SingleOrDefault(r => r.Name == "Microsoft 中文(简体)手写识别器");
inkRecognizerContainer.SetDefaultRecognizer(recognizer);
if (token.IsCancellationRequested)
    return;

IReadOnlyList<InkRecognitionResult> results = await inkRecognizerContainer.RecognizeAsync(inkCanvas.InkPresenter.StrokeContainer, InkRecognitionTarget.All);

foreach (InkRecognitionResult result in results)
{
    //获得识别结果
    foreach (string text in result.GetTextCandidates())
    {
        
    }
}
```

#### 示例代码
[HandwritingDemo](https://github.com/zLulus/NotePractice/tree/dev3/UWP/HandwritingDemo)

#### 参考资料
[Ink Analysis sample](https://docs.microsoft.com/zh-cn/samples/microsoft/windows-universal-samples/inkanalysis/)   
[InkAnalysis](https://github.com/microsoft/Windows-universal-samples/tree/main/Samples/InkAnalysis/cs)    