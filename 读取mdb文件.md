OdbcConnection、OleDbConnection均可读取mdb文件   

## OleDbConnection
```C#
private static void UseOleDbConnection(string filePath,string sql)
{
	var myConnectionString = @"Provider=Microsoft.Jet.OLEDB.4.0;" +
				   $"Data Source={filePath};" +
				   "Persist Security Info=True;" +
				   "Jet OLEDB:Database Password=myPassword;";
	using (OleDbConnection myConnection = new OleDbConnection())
	{
		// 打开OleDb连接
		myConnection.ConnectionString = myConnectionString;
		myConnection.Open();

		// 执行查询
		OleDbCommand cmd = myConnection.CreateCommand();
		cmd.CommandText = sql;
		OleDbDataReader reader = cmd.ExecuteReader(CommandBehavior.CloseConnection); // 完成查询操作后关闭连接

		// 加载数据到DataTable
		DataTable myDataTable = new DataTable();
		myDataTable.Load(reader);
	}
}
```

## OdbcConnection
```C#
private static void UseOdbcConnection(string filePath, string sql)
{
	var myConnectionString = @"Driver={Microsoft Access Driver (*.mdb)};" + $"Dbq={filePath};Uid=Admin;Pwd=;";
	using (OdbcConnection myConnection = new OdbcConnection())
	{
		// 打开OleDb连接
		myConnection.ConnectionString = myConnectionString;
		myConnection.Open();

		// 执行查询
		OdbcDataAdapter pAdapter = new OdbcDataAdapter(sql, myConnection);
		DataTable dataTable = new DataTable();
		pAdapter.Fill(dataTable);
	}
}
```

## ODBC & Ole Db
OleDbConnection类的对象连接支持OLE DB的数据库，如Access；而OdbcConnection类的对象连接任何支持ODBC的数据库     
二者的区别和联系：[ODBC、OLEDB和ADO之间的关系 ，以及性能比较](https://www.cnblogs.com/dachuang/p/8615754.html)    

#### 示例代码
[ReadMdbFileDemo](https://github.com/zLulus/NotePractice/blob/dev3/Console/CodeLibrary/ReadMdbFiles/ReadMdbFileDemo.cs)   

#### 参考资料
[How to connect to a MS Access file (mdb) using C#?](https://stackoverflow.com/questions/10374808/how-to-connect-to-a-ms-access-file-mdb-using-c)    
[各版本Access连接字符串写法](https://www.connectionstrings.com/access-2013/)     
[OleDbConnection 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.data.oledb.oledbconnection?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)    
[OdbcConnection 类](https://docs.microsoft.com/zh-cn/dotnet/api/system.data.odbc.odbcconnection?view=netframework-4.8&WT.mc_id=DT-MVP-5003010)    