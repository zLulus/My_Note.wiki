JQuery.ajax=$.ajax
ajax请求异步刷新页面=把需要异步刷新的页面单独写成一个.cshtml进行操作
$.ajax({});   -------ajax方法。
type：  ------- 类型，此处为“POST”  还有  "GET"类型。必须全部大写。View和Controller请求方式保持一致。
url：    ------- 调用的Action   书写格式  /controller/action 
         controller为文件夹的名字，即不加后缀”controller”
data:  -------  参数，没有为""
success: function (sesponseTest) {}   ------- 回调函数，就是当我的Action 执行完后，执行的方法。sesponseTest为Action返回的内容。
 $("#txt1").val(sesponseTest);   ------- 把返回的字符串赋值给文本框。

eg.
$(document).ready(function() {
        $("#b01").click(function() {
            $.ajax({
                type: "GET",
                url: "/Home/GetWord",
                data: "",
                success: function () {
                    alert("Success!");
                }
            });
        })
    });
1、无参数GET

$(document).ready(function() {
        $("#b01").click(function() {
            $.ajax({
               type:"GET",
               url: "/Home/GetWord",
               data: "",
               success: function () {
                   alert("Success!");
                }
            });
        })
    });
对应HomeController里面一个GetWord的无参数方法
2、有参数GET

$(document).ready(function() {
        $("#btnSub").click(function () {
            var tvalue = $("#txt1").val();
            $.ajax({
                type: "GET",
               url: "/Home/GetWord2",
               data: "name=" +"123",
               success: function () {
                   alert("Success save " +"123" +".doc!");
                }
            });
        });
    });
对应HomeController里面一个GetWord2的有参数方法
GetWord2的参数为name，View和Controller的参数必须一致
public void GetWord2(string name){}
3、多参数POST

$(document).ready(function() {
        $("#btnSub3").click(function () {
            var tvalue = $("#txt1").val();
            $.ajax({
                type: "POST",
                url: "/Home/GetWord3",
                data: "name=" +"321"+"&&"+"content="+"tuhu",
                success: function () {
                    alert("Success save" +"321" +".doc!");
                }
            });
        });
    });
多个参数呢，data的每个参数请用&&分开，如（data:"id=12345&&str=test",）……
[System.Web.Http.HttpPost]
public void GetWord3(string name,string content){}
4、有返回值

返回值命名为count
        $(document).ready(function () {
            $("#btn1").click(function() {
                $.ajax({
                    type: "GET",
                    url: "/Home/CreateData",
                    data: "count=" +"123",
                    success: function (count) {
                        alert("Success Create"+count+" Data.");
                    }
                });
            });
        });
后台函数返回值
public int CreateData(int count)
        {
            int realCount = 0;
            string _strConn = "DataSource=115.28.102.108;InitialCatalog=test2;uid=sa;password=Woshizenglu9501;";
            using (SqlConnection connection =newSqlConnection(_strConn))
            {
                connection.Open();
                for (int i = 0; i <count; i++)
                {
                   realCount+=connection.Execute(
                        string.Format("insert intoDividPages(\"name\",\"phoneNumber\") VALUES('{0}','{1}')",
                        "roro" + i,"13654556" + i));
                }
            }
            return realCount;
        }
5、小结

(1)Ajax可以是POST/GET

(2)传参方式

“key”:value, “key”:value

data:{”index”:index,”name”:name….}
key:value, key:value

data:{index:index,name:name….}
“key=”+value+”&&”+

data:”index=”+index+”&&”+”name=”+name…
(3)取值

方法的参数列表

Public ActionResult GetData(int index,string name){…}
Request[“name”]

public ActionResult GetData{int index=Request[“Index”];….}
类对象

public ActionResult AddNews(userModel user)
{
   string a=user.text1;
   string b=user.text2;
}
从MVC封装的FormCollection容器中读取

public ActionResult AddNews(FormCollectionform)
{
   string a=form["text1"];
   string b=form["text2"];
}
(4)其他 get方法

window.open("/Accounting/ExportOverdueOrderForShop?type="+ type + "&orderno=" +orderno+"&shopName="+$("#shopName").val());