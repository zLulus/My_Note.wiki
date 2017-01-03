# 思路

# 例子
数据结构


前台
地区搜索：@Html.DropDownList("Provinces",new SelectList(ViewBag.Provinceas System.Collections.IEnumerable,"PKID", "RegionName"), "请选择")
            &nbsp;&nbsp;
            <selectid="Citys">
                <optionvalue="">请选择</option>
            </select>
            &nbsp;&nbsp;
            <selectid="Districts">
                <optionvalue="">请选择</option>
            </select>
ｊｓ
$("#Provinces").change(function () {
        var self = $(this);
        var parentId =self.val();
        if (parentId != "") {
            $("#Province").val(self.find("option:selected").val());
            var option =GetRegion(parentId);
            $("#Citys").html(option);
            $("#Districts").html("<optionvalue=''>---请选择---</option>");
        } else {
            $("#Citys").html("<optionvalue=''>---请选择---</option>");
            $("#Districts").html("<optionvalue=''>---请选择---</option>");
        }
});
$("#Citys").change(function () {
        var self = $(this);
        var parentId =self.val();
        if (parentId != "") {
            $("#City").val(self.find("option:selected").val());
            $("#RegionID").val(parentId);
            var option =GetRegion(parentId);
            $("#Districts").html(option);
        } else {
            $("#Districts").html("<optionvalue=''>---请选择---</option>");
        }
    });
 
    function GetRegion(parentId) {
        var option = "<optionvalue=''>---请选择---</option>";
        $.ajax({
            type: "get",
            url: "/Order/SelectCity",
            data: { "parentId": parentId },
            async: false,
            success: function (city) {
                $.each(city, function (index, item) {
                    option += "<optionvalue=" + item.Pkid+ ">" + item.RegionName +"</option>";
                });
            }
        });
        return option;
    }　

后台
ViewBag.Provinces = DalRegion.SelectRegions(0);
public ActionResult SelectCity(int parentId)
        {
            var regions = DalRegion.SelectRegions(parentId);
            return Json(regions, JsonRequestBehavior.AllowGet);
        }
