返回string,返回匿名对象 TODO
$.ajax({
                    type: "POST",
                    url: "/FeeInfo/AddAssetType",
                    data: { "AssetTypeCode": AssetTypeCode,"AssetTypeName": AssetTypeName },
                    success: function (result) {
                        layer.alert(result, '提示');
                        if(result=="添加固定资产类别成功")
                        {
                           layer.close(layerOpen);//疯狂模式，关闭层
                            SearchClick();
                        }
                    }
                });
public ActionResult AddAssetType(string AssetTypeCode,string AssetTypeName)
        {
            FeeInfoManager manager =new FeeInfoManager();
            string result =manager.AddAssetType(AssetTypeCode, AssetTypeName);
            return Json(result, JsonRequestBehavior.AllowGet);
        }