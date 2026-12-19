以下为子域名
apps.microsoft.com
copilot.microsoft.com
forms.microsoft.com
wwwqa.microsoft.com
www.microsoft.com
staticview.microsoft.com
privacy.microsoft.com

# Day 6：子域名收集与 SSL/TLS 证书分析

## 一、学习目标

学习如何发现企业公开子域名，并通过 SSL/TLS 证书获取域名信息。

本次调查对象：`microsoft.com`

## 二、认识子域名

主域名：

```text
microsoft.com
```

子域名示例：

```text
www.microsoft.com
login.microsoft.com
apps.microsoft.com
copilot.microsoft.com
```

子域名可以有多级：

```text
microsoft.com
└── login.microsoft.com
    └── account.login.microsoft.com
```

注意：判断域名归属，要看域名结构，不能只看名称中是否包含 Microsoft。

## 三、方法一：使用 Google 搜索

在 Google 搜索框输入：

```text
site:microsoft.com
```

作用：查找 Google 已收录的指定域名范围内的网页。

本次发现：

```text
apps.microsoft.com
copilot.microsoft.com
forms.microsoft.com
```

注意：搜索引擎只能找到部分已收录内容，不代表企业的全部子域名。

## 四、方法二：使用 crt.sh 查询证书

查询网站：

https://crt.sh/

搜索：

```text
%.microsoft.com
```

crt.sh 可以查询公开的 SSL/TLS 证书透明度记录。

### 认识查询结果

| 字段 | 含义 |
|---|---|
| crt.sh ID | 证书记录编号 |
| Not Before | 证书生效时间 |
| Not After | 证书到期时间 |
| Common Name | 证书主体名称 |
| Matching Identities | 匹配到的域名 |
| Issuer Name | 证书颁发机构 |

查询时遇到过 502 Bad Gateway，后来成功获取了证书记录。

页面还提示：

```text
Sorry, your search results have been truncated.
```

意思是查询结果过多，网站只展示了部分记录。

## 五、认识 SAN 字段

SAN 全称：

Subject Alternative Name（主题备用名称）。

作用：记录一张证书适用的其他域名。

本次查询到：

```text
wwwqa.microsoft.com
www.microsoft.com
staticview.microsoft.com
i.s-microsoft.com
microsoft.com
c.s-microsoft.com
privacy.microsoft.com
```

其中：

- `wwwqa.microsoft.com`：属于 microsoft.com。
- `www.microsoft.com`：属于 microsoft.com。
- `staticview.microsoft.com`：属于 microsoft.com。
- `i.s-microsoft.com`：不属于 microsoft.com。
- `microsoft.com`：主域名。
- `c.s-microsoft.com`：不属于 microsoft.com。
- `privacy.microsoft.com`：属于 microsoft.com。

**核心知识：** SAN 可以帮助我们发现一张证书对应的多个域名，但不能证明这些域名目前仍在使用。

## 六、方法三：使用 PowerShell 获取网站证书

当 crt.sh 或其他查询网站无法正常使用时，可以通过 PowerShell 直接连接网站，查看服务器返回的证书。

### 第一步：建立 TCP 连接

```powershell
$tcp = New-Object Net.Sockets.TcpClient("www.microsoft.com", 443)
```

解释：

- `$tcp`：保存连接对象的变量。
- `New-Object`：创建一个对象。
- `TcpClient`：用于建立 TCP 连接。
- `www.microsoft.com`：目标域名。
- `443`：HTTPS 常用端口。

执行后没有输出是正常的。

### 第二步：建立 SSL/TLS 通道

```powershell
$ssl = New-Object Net.Security.SslStream($tcp.GetStream(), $false, { $true })
```

解释：

- `SslStream`：在 TCP 连接上建立 TLS 通信。
- `GetStream()`：获取 TCP 数据流。
- `{ $true }`：无条件接受服务器证书，不进行正常的证书验证。

注意：这种写法只适合临时查看证书，不能用于正式业务程序，否则可能接受伪造证书。

### 第三步：开始 TLS 握手

```powershell
$ssl.AuthenticateAsClient("www.microsoft.com")
```

作用：以客户端身份与服务器进行 TLS 握手，服务器会提供证书。

### 第四步：提取网站证书

```powershell
$cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2($ssl.RemoteCertificate)
```

解释：

- `RemoteCertificate`：获取服务器提供的证书。
- `X509Certificate2`：将证书转换为方便读取的格式。
- `$cert`：保存证书对象。

### 第五步：查看证书信息

```powershell
$cert.Subject
$cert.Issuer
$cert.NotBefore
$cert.NotAfter
$cert.SerialNumber
$cert.SignatureAlgorithm.FriendlyName
```

| 字段 | 含义 |
|---|---|
| Subject | 证书主体 |
| Issuer | 证书颁发机构 |
| NotBefore | 证书生效时间 |
| NotAfter | 证书到期时间 |
| SerialNumber | 证书序列号 |
| SignatureAlgorithm | 证书签名算法 |

也可以一次性查看：

```powershell
$cert | Format-List Subject, Issuer, NotBefore, NotAfter, SerialNumber, SignatureAlgorithm
```

### 第六步：查看 SAN 域名

```powershell
($cert.Extensions | Where-Object { $_.Oid.Value -eq "2.5.29.17" }).Format($true)
```

解释：

- `Extensions`：证书扩展信息。
- `Where-Object`：筛选指定内容。
- `2.5.29.17`：SAN 扩展的固定编号。
- `Format($true)`：将 SAN 内容格式化为易读文本。

输出示例：

```text
DNS Name=www.microsoft.com
DNS Name=login.microsoft.com
DNS Name=microsoft.com
```

这些域名是该证书列出的适用名称。

### 第七步：释放连接

```powershell
$ssl.Dispose()
$tcp.Close()
```

作用：释放 TLS 和 TCP 连接资源。

### 常见问题
| 问题 						说明 |
| 执行命令没有输出 		| 创建连接或保存对象时没有输出是正常的 |
| 两次证书序列号不同 		| 网站可能使用不同证书，服务器也可能进行了证书更新 |
| 远程主机强制关闭连接		| 可能是网络问题或服务器主动断开连接 |
| 更换查询网站 			| 修改连接和握手命令中的域名 |

## 七、今日学习成果
1. 学会使用 Google 的 `site:` 搜索子域名。
2. 学会使用 crt.sh 查询公开证书记录。
3. 理解 SAN 字段及其用途。
4. 掌握子域名层级和归属判断。
5. 学会使用 PowerShell 获取网站证书。
6. 能够查看证书主体、颁发机构、有效期和 SAN 信息。
7. 学会保存子域名清单。

实验文件：
E:\Projects\OSINT-Lab\02-Experiments\day6-subdomains.txt
## 八、核心记忆
- 子域名收集：发现企业公开的域名入口。
- crt.sh：查询公开证书记录。
- SAN：查看证书适用的多个域名。
- PowerShell：直接连接网站并读取服务器证书。
- TLS 证书：用于验证网站身份并支持加密通信。
