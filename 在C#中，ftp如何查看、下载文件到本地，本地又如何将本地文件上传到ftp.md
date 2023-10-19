在 C# 中，可以通过 `FtpWebRequest` 类和 `WebClient` 类来实现 FTP 文件操作。下面分别介绍如何查看、下载和上传 FTP 文件：

1. 查看FTP文件

要查看 FTP 文件的详细信息，可以使用 `FtpWebRequest` 类的 `ListDirectoryDetails` 方法。具体实现步骤如下：

```csharp
string serverUri = "ftp://ftp.example.com";
string username = "username";
string password = "password";

// 创建 FTP 请求对象
FtpWebRequest request = (FtpWebRequest)WebRequest.Create(serverUri);
request.Method = WebRequestMethods.Ftp.ListDirectoryDetails;
request.Credentials = new NetworkCredential(username, password);

// 发送 FTP 请求并获取响应
using (FtpWebResponse response = (FtpWebResponse)request.GetResponse())
{
    // 读取并输出 FTP 返回的详细信息
    using (StreamReader reader = new StreamReader(response.GetResponseStream()))
    {
        Console.WriteLine(reader.ReadToEnd());
    }
}
```

在上述代码中，我们创建一个FTP请求对象，并通过指定账号密码、发送FTP请求并获取响应的方式读取FTP返回的详细信息。您可以自行解析返回的信息并进行进一步的操作。

2. 下载FTP文件

要下载FTP文件，可以使用 `WebClient` 类的 `DownloadFile` 方法。具体实现步骤如下：

```csharp
string serverUri = "ftp://ftp.example.com/remote/file.txt";
string username = "username";
string password = "password";
string localPath = "C:\\Local\\file.txt";

// 创建 WebClient 对象，指定 FTP 认证信息
WebClient client = new WebClient();
client.Credentials = new NetworkCredential(username, password);

// 下载并保存 FTP 文件
client.DownloadFile(serverUri, localPath);
```

在上述代码中，我们创建一个WebClient对象，并指定FTP认证信息，然后通过指定远程FTP文件路径和本地要保存的路径来下载FTP文件。

3. 上传本地文件到FTP

要上传本地文件到FTP服务器上，可以使用 `WebClient` 类的 `UploadFile` 方法。具体实现步骤如下：

```csharp
string serverUri = "ftp://ftp.example.com/upload/file.txt";
string username = "username";
string password = "password";
string localPath = "C:\\Local\\file.txt";

// 创建 WebClient 对象，指定 FTP 认证信息
WebClient client = new WebClient();
client.Credentials = new NetworkCredential(username, password);

// 上传本地文件到 FTP 服务器
client.UploadFile(serverUri, localPath);
```

在上述代码中，我们创建一个WebClient对象，并指定FTP认证信息，然后通过指定本地文件路径和远程FTP要保存的路径来上传本地文件。

请注意，FTP 操作也需要确保您的账号拥有相应的权限，您可能需要为账号开通上传、下载等权限。