引用
```
SSH.NET
```

```C#
string publicIP = "";
int publicPort = 22;
string userName = "root";
string password = "";
string command = "your command";
using (SshClient client = new SshClient(publicIP, publicPort, userName, password))
{
    client.Connect();

    SshCommand sshCommand = client.CreateCommand(command);


    IAsyncResult asyncResult = sshCommand.BeginExecute();

    while (!asyncResult.IsCompleted)
        await Task.Delay(10);

    string result;

    if (sshCommand.ExitStatus == 0)
        result = sshCommand.Result;
    else
        result = sshCommand.Error;

    Console.WriteLine($"{sshCommand.ExitStatus}:");
    Console.WriteLine($"{result}");
}
```

#### 示例代码
[ConnectLinuxTestDemo](https://github.com/zLulus/NotePractice/blob/dev3/Console/DotNet6/DotNet6.CodeLibrary/ConnectLinuxTest/ConnectLinuxTestDemo.cs)

#### 参考资料
[SSH.NET](https://github.com/sshnet/SSH.NET/)