前台  +引用layerui
<scriptsrc="~/Scripts/bootstrap.min.js"></script>
<scriptsrc="~/Scripts/bootstrap-filestyle.min.js"></script>
<styletype="text/css">
    /* ul li以横排显示 */
    /* 所有class为menu的div中的ul样式 */
    div.menu ul {
        list-style: none; /* 去掉ul前面的符号 */
        padding: 0px; /* 与内部元素的距离为0 */
        width: auto; /* 宽度根据元素内容调整 */
    }
        /* 所有class为menu的div中的ul中的a样式(包括尚未点击的和点击过的样式) */
        div.menu ul li a,div.menuulli a:visited {
            background-color: #ecf0f1; /* 背景色 */
            border: 1px #4e667d solid;/*边框*/
            color: #dde4ec; /* 文字颜色 */
            display: block; /* 此元素将显示为块级元素，此元素前后会带有换行符 */
            line-height: 1.35em; /* 行高 */
            padding: 4px 20px; /*内部填充的距离*/
            text-decoration: none; /* 不显示超链接下划线 */
            white-space: nowrap; /* 对于文本内的空白处，不会换行，文本会在在同一行上继续，直到遇到 <br> 标签为止。 */
        }
            /* 所有class为menu的div中的ul中的a样式(鼠标移动到元素中的样式) */
            div.menu ul li a:hover {
                background-color: #bfcbd6; /* 背景色 */
                color: #465c71; /* 文字颜色 */
                text-decoration: none; /* 不显示超链接下划线 */
            }
            /* 所有class为menu的div中的ul中的a样式(鼠标点击元素时的样式) */
            div.menu ul li a:active {
                background-color: #ecf0f1; /* 背景色 */
                color: #cfdbe6; /* 文字颜色 */
                text-decoration: none; /* 不显示超链接下划线 */
            }
 
    .info-title {
        width: 10%;
        font-weight: bold;
        height: 30px;
    }
 
    .info-content {
        width: 40%;
        height: 30px;
    }
 
    .info-margin {
        margin: 3px;
    }
</style>
 
<div class="panelpanel-default">
<inputid="imagePath"type="hidden"value=""/> @*图片路径*@
    <inputid="count"type="hidden"value="0"/>    @*图片控件编号，递增*@
<input id="isUpload" type="hidden"value="0"/> @*是否在上传图片，0-没有，1-有*@
<divclass="t-box-wrapper">
            <divclass="t-box-title">
                <divclass="t-box-lefttext-success">
                    <label>图片信息</label>
                </div>
                <divclass="t-box-right">
                    <iclass="t-box-mergefa fa-angle-up"style="font-size:18px;cursor:pointer;"></i>
                </div>
                <divstyle="clear:both"></div>
            </div>
            <divstyle="margin-top:5px;"><inputtype="file"id="localImag1"name="localImag1"onchange="UploadPicture('localImag1',this);"style="cursor:pointer;"multiple="multiple"></div>
            <divstyle="margin-top:5px;">当前已上传图片：</div>
            <divclass="t-box-content"data-status="open">
                <divclass="row">
                    <divid="pictureDiv"></div>
                </div>
            </div>
        </div>
</div>
 
<script>
    var layerOpen = null;   //弹窗变量
    //上传图片弹窗
    $(document).ready(function () {
       
$('#localImag1').filestyle({
            input: false,
            buttonName: 'btn-primary',
            buttonText: "选择图片",
            icon: false
        });
    });
    //上传图片
    function UploadPicture(inputId, obj) {
        var array = new Array('.gif', '.jpeg', '.png', '.jpg', '.bmp'); //可以上传的文件类型
        if (obj.value == '') {
            layer.alert("让选择要上传的图片!",'提示');
            return false;
        } else if (obj.value.indexOf("=") > 0) {
            layer.alert("图片名中包含特殊字符,请重新命名",'提示');
            return false;
        } else {
            $("#isUpload").val(1);   //记录正在上传图片
            $.ajaxFileUpload({
                url: '/Accounting/UploadPicture',
                secureuri: false,
                fileElementId: inputId,
                dataType: 'json',
                async: false,
                success: function (result) {
                    var responseResult =result.SImage;
                    if (result.BImage !="" &&result.SImage !="") {
                        var path = $("#imagePath").val();
                        path = path +result.SImage + ";";
                        $("#imagePath").val(path);
                       ShowPicture(result.SImage);
                    } else {
                        layer.alert('图片上传失败，请重试！','提示');
                    }
                    $("#isUpload").val(0);   //在完成图片路径存储之后，恢复为没有上传图片状态
                }
            });
 
        }
    }
    //显示上传成功的图片
    function ShowPicture(href) {
        var pictureDiv =document.getElementById("pictureDiv");
        var div =document.createElement("div");
        div.className = "menu";
        div.style = "display:inline-block;margin-left:5px;";
        var ul =document.createElement("ul");
 
        var li1 =document.createElement("li");
        var a =document.createElement("a");
        a.target = "_blank";
        a.href = href;
 
        var img =document.createElement("img");
        img.src = href;
        img.height = 150;
        img.width = 200;
        a.appendChild(img);
        li1.appendChild(a);
 
        var li2 =document.createElement("li");
        var bt =document.createElement("button");
        bt.innerHTML = '删除';
        bt.className = "btnbtn-default";
        bt.style = "margin-top:3px;float:right;";
        bt.onclick = function () {
            //父div的id；bt的父节点li的前一个节点li的子节点的第一个a的href
            DeletePicture(this.parentNode.parentNode.parentNode.id,this.parentNode.previousSibling.childNodes[0].href);
        };
        li2.appendChild(bt);
 
        ul.appendChild(li1);
        ul.appendChild(li2);
 
        var pictureCount = $("#count").val();
        div.id = "pictureUl" + pictureCount;
        pictureCount++;
        $("#count").val(pictureCount);
 
        div.appendChild(ul);
        pictureDiv.appendChild(div);
    }
    //删除图片
    function DeletePicture(id, href) {
        //在界面上删除
        var pictureDiv =document.getElementById("pictureDiv");
        var target =document.getElementById(id);
        pictureDiv.removeChild(target);
        //在imagePathinput中删除   提交才生效
        var path = $("#imagePath").val();
        path = path.replace(href + ";", "");
        $("#imagePath").val(path);
    }
</script>
 
后台
//上传图片 新增门店资产、修改门店资产使用
        public ActionResult UploadPicture()
        {
            var _SImage = string.Empty;
            Exception ex =null;
            try
            {
                if(Request.Files.Count > 0)
                {
                    var Imgfile =Request.Files[0];
                    var ext = Path.GetExtension(Imgfile.FileName);
                    var client = new WcfClinet<IFileUpload>();
                    //存的时候用相对路径
                    var ImageFilePath =WebConfigurationManager.AppSettings["UploadShopAsset_image"];
                    _SImage = ImageFilePath + Guid.NewGuid().ToString()+ ext;
                    var buffer = new byte[Imgfile.ContentLength];
                   Imgfile.InputStream.Read(buffer, 0, buffer.Length);
                    var result_2 =client.InvokeWcfClinet(w => w.UploadImage(_SImage, buffer, 1000, 1000));
                    return Json(new
                    {
                        //读的时候用网址  http://image.tuhu.test/   +相对路径  /yewu/tuhu_shop/ShopAsset/  +GUID
                        SImage = WebConfigurationManager.AppSettings["UploadDoMain"] + _SImage,
                        Msg = "上传成功"
                    }, "text/html");
                }
            }
            catch (Exception error)
            {
                ex = error;
            }
            return Json(new
            {
                //读的时候用网址  http://image.tuhu.test/   +相对路径  /yewu/tuhu_shop/ShopAsset/  +GUID
                SImage = "",
                Msg = ex != null ? ex.Message :""
            }, "text/html");
        }


上传图片状态判断

利用隐藏控件，记录值：开始上传、上传完成修改该值
