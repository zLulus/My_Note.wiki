#### WKT To WKB
```C#
private static byte[] ConvertWKTToWKB(string wkt)
{
	WKBWriter writer = new WKBWriter();
	WKTReader reader = new WKTReader();
	var wkb = writer.Write(reader.Read(wkt));
	return wkb;
}
```

#### WKB To WKT
```C#
private static string ConvertWKBToWKT(byte[] wkbBytes)
{
	WKBReader reader = new WKBReader();
	WKTWriter writer = new WKTWriter();
	var wktText = writer.Write(reader.Read(wkbBytes));
	return wktText;
}
```

#### WKT To Geometry
```C#
WKTReader reader = new WKTReader();
NetTopologySuite.Geometries.Geometry geom = reader.Read(WKTText);
```

#### Geometry To WKT
```C#
WKTWriter writer = new WKTWriter();
var wkt = writer.Write(geo);
```

#### GeoJSON To Geometry
```C#
//引用NetTopologySuite.IO.GeoJSON
//https://github.com/NetTopologySuite/NetTopologySuite.IO.GeoJSON
GeoJsonReader reader = new GeoJsonReader();
var geometry = reader.Read<NetTopologySuite.Geometries.Geometry>(geoJSONText);
```

#### WKB To Geometry
```C#
WKBReader reader = new WKBReader();
NetTopologySuite.Geometries.Geometry geom = reader.Read(wkbBytes);
```

#### #### Geometry To WKB
```C#
WKBWriter writer = new WKBWriter();
var bytes= writer.Write(geo);
```

#### 示例代码
[ConvertDataWindow](https://github.com/zLulus/NotePractice/blob/dev3/WPF/ArcGISWpfDemo/Demo/Datas/ConvertDataWindow.xaml.cs)

#### 参考资料
[NetTopologySuite.IO](https://nettopologysuite.github.io/NetTopologySuite/api/NetTopologySuite.IO.html)