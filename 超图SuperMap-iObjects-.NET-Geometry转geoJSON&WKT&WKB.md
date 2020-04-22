关键代码
```C#
var geoJSONTxt = Toolkit.GeometryToGeoJson(geometry);
var bytes = Toolkit.GeometryToWKB(geometry);
var wktTxt = Toolkit.GeometryToWKT(geometry);
```

`SuperMap.Data.Toolkit`中包含:
```C#
static byte[] GemetryToWKB(Geometry geometry);
static string GemetryToWKT(Geometry geometry);
Geometry GeoJsonToGeometry(string strGeoJson);
static void Geometry2ByteArray(Geometry geo, UGByteArray* arOutput);
static string GeometryToGeoJson(Geometry geometry);
static byte[] GeometryToWKB(Geometry geometry);
static string GeometryToWKT(Geometry geometry);
static PrjCoordSys PrjFromWKT(string wkt);
static string PrjToWKT(PrjCoordSys prj);
static Geometry WKBToGemetry(byte[] WKBDate);
static Geometry WKBToGeometry(byte[] WKBDate);
static Geometry WKTToGemetry(string strWKT);
static Geometry WKTToGeometry(string strWKT);
```
记住命名空间，查询帮助文档即可    

#### 示例代码
[ConvertDataWindow](https://github.com/zLulus/NotePractice/blob/dev3/WPF/SuperMapWpfDemo/ConvertDataWindow.xaml.cs)   

#### 参考资料
[将geometry怎么转换成WKT？](http://ask.supermap.com/45122)    
