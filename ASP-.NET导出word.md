引用库Microsoft.Office.Interop.Word
设置库的属性”嵌入互操作类型”为false


```C#
    Object Nothing = System.Reflection.Missing.Value;
            Directory.CreateDirectory("C:/Test"); //创建文件所在目录
            string name = "test.doc";
            object filename = "C://Test//" + name; //文件保存路径
            Microsoft.Office.Interop.Word._Application WordApp = new Microsoft.Office.Interop.Word.ApplicationClass();                           //创建Word文档
            //Application WordApp = new ApplicationClass();
            Document WordDoc = WordApp.Documents.Add(ref Nothing, ref Nothing, ref Nothing, ref Nothing);

            //添加页眉
            WordApp.ActiveWindow.View.Type = WdViewType.wdOutlineView;
            WordApp.ActiveWindow.View.SeekView = WdSeekView.wdSeekPrimaryHeader;
            WordApp.ActiveWindow.ActivePane.Selection.InsertAfter("[页眉内容]");
            WordApp.Selection.ParagraphFormat.Alignment = WdParagraphAlignment.wdAlignParagraphRight;//设置右对齐
            WordApp.ActiveWindow.View.SeekView = WdSeekView.wdSeekMainDocument;//跳出页眉设置

            WordApp.Selection.ParagraphFormat.LineSpacing = 15f;//设置文档的行间距

            /*WordDoc.PageSetup.Orientation = Word.WdOrientation.wdOrientLandscape; //设置页面为纵向
                        WordDoc.PageSetup.PageHeight = WordApp.CentimetersToPoints(21F);
                        WordDoc.PageSetup.PageWidth = WordApp.CentimetersToPoints(29.7F);
                        WordDoc.PageSetup.TopMargin = 57; //设置上边距
                        WordDoc.PageSetup.BottomMargin = 57;//设置下边距
                        WordDoc.PageSetup.LeftMargin = 57;//设置左边距
                        WordDoc.PageSetup.RightMargin = 57;//设置右边距*/

            //移动焦点并换行
            object count = 14;
            object WdLine = WdUnits.wdLine;//换一行;
            WordApp.Selection.MoveDown(ref WdLine, ref count, ref Nothing);//移动焦点
            WordApp.Selection.TypeParagraph();//插入段落

            //文档中创建表格
            Table newTable = WordDoc.Tables.Add(WordApp.Selection.Range, 12, 3, ref Nothing, ref Nothing);
            //设置表格样式
            newTable.Borders.OutsideLineStyle = WdLineStyle.wdLineStyleThickThinLargeGap;
            newTable.Borders.InsideLineStyle = WdLineStyle.wdLineStyleSingle;
            newTable.Columns[1].Width = 100f;
            newTable.Columns[2].Width = 220f;
            newTable.Columns[3].Width = 105f;

            //填充表格内容
            newTable.Cell(1, 1).Range.Text = "产品详细信息表";
            newTable.Cell(1, 1).Range.Bold = 2;//设置单元格中字体为粗体
                                               //合并单元格
            newTable.Cell(1, 1).Merge(newTable.Cell(1, 3));
            WordApp.Selection.Cells.VerticalAlignment = WdCellVerticalAlignment.wdCellAlignVerticalCenter;//垂直居中
            WordApp.Selection.ParagraphFormat.Alignment = WdParagraphAlignment.wdAlignParagraphCenter;//水平居中

            //填充表格内容
            newTable.Cell(2, 1).Range.Text = "产品基本信息";
            newTable.Cell(2, 1).Range.Font.Color = WdColor.wdColorDarkBlue;//设置单元格内字体颜色
                                                                           //合并单元格
            newTable.Cell(2, 1).Merge(newTable.Cell(2, 3));
            WordApp.Selection.Cells.VerticalAlignment = WdCellVerticalAlignment.wdCellAlignVerticalCenter;

            //填充表格内容
            newTable.Cell(3, 1).Range.Text = "品牌名称：";
            newTable.Cell(3, 2).Range.Text = "途虎";
            //纵向合并单元格
            newTable.Cell(3, 3).Select();//选中一行
            object moveUnit = WdUnits.wdLine;
            object moveCount = 5;
            object moveExtend = WdMovementType.wdExtend;
            WordApp.Selection.MoveDown(ref moveUnit, ref moveCount, ref moveExtend);
            WordApp.Selection.Cells.Merge();

            WordDoc.SaveAs(ref filename, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing, ref Nothing);
            WordDoc.Close(ref Nothing, ref Nothing, ref Nothing);
            WordApp.Quit(ref Nothing, ref Nothing, ref Nothing);
```