效果如图    
![20201214_154224](https://user-images.githubusercontent.com/19277908/102053671-13173e80-3e23-11eb-963c-b94d8e796027.gif)   

#### 使用FolderBrowserDialog
```C#
System.Windows.Forms.FolderBrowserDialog dialog = new System.Windows.Forms.FolderBrowserDialog();
System.Windows.Forms.DialogResult result = dialog.ShowDialog();

if (result == System.Windows.Forms.DialogResult.Cancel)
{
    return;
}
selectFolrderPathTextBlock.Text = dialog.SelectedPath.Trim();
```

#### 使用FolderBrowserDialog
```C#
//引用WindowsAPICodePack
var dialog = new CommonOpenFileDialog();
dialog.IsFolderPicker = true;
CommonFileDialogResult result = dialog.ShowDialog();
if (result == CommonFileDialogResult.Ok)
{
    selectFolrderPathTextBlock.Text = dialog.FileName;
}
```

#### 示例代码
[SelectFolder](https://github.com/zLulus/NotePractice/tree/dev3/WPF/WpfDemo/SelectFolder)

#### 参考资料
[OpenFileDialog In WPF](https://www.c-sharpcorner.com/uploadfile/mahesh/openfiledialog-in-wpf/)   
[C# OPENFILEDIALOG打开文件对话框（详解）](https://www.cnblogs.com/tinaluo/p/6636073.html)