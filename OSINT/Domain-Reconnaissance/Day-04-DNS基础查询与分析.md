

# Day 4：DNS 基础查询与分析

## 一、今天学习什么？

DNS 可以理解为互联网的电话簿。

我们访问网站时，通常输入的是域名，例如：

`www.microsoft.com`

但计算机需要通过 DNS 查询相关网络信息，才能找到访问目标。

今天主要学习如何使用 `nslookup` 查询域名信息。

## 二、常见 DNS 记录

| 记录类型 | 作用 | 简单理解 |
|---|---|---|
| A | 查询 IPv4 地址 | 查网站的 IPv4 地址 |
| AAAA | 查询 IPv6 地址 | 查网站的 IPv6 地址 |
| CNAME | 查询域名别名 | 查一个域名指向哪个域名 |
| MX | 查询邮件服务器 | 查企业邮件由谁接收 |
| NS | 查询名称服务器 | 查谁负责提供域名解析 |
| TXT | 查询文本信息 | 查域名公开的验证和安全信息 |

## 三、实际操作

研究对象：Microsoft（微软）

使用工具：Windows CMD、nslookup

### 1. 查询网站 IP 地址

命令：

```cmd
nslookup -type=A www.microsoft.com
nslookup -type=AAAA www.microsoft.com
```

查询结果：

- IPv4：`23.35.101.225`
- IPv6：返回了多个地址。

作用：了解域名对应的 IP 地址。

### 2. 查询 CNAME

命令：

```cmd
nslookup www.microsoft.com
```

查询中发现：

```text
www.microsoft.com
       ↓
www.microsoft.com-c-3.edgekey.net
       ↓
e13678.dscb.akamaiedge.net
```

解释：

微软域名的解析涉及 Akamai。

Akamai 是一家 CDN 服务商，可以帮助网站更快地向不同地区的用户提供内容。

**记住：CNAME 就是一个域名指向另一个域名。**

### 3. 查询 MX

命令：

```cmd
nslookup -type=MX microsoft.com
```

查询结果：

```text
microsoft-com.mail.protection.outlook.com
```

解释：

MX 记录用于查询企业的邮件接收服务器。

本次查询发现，微软域名的邮件接收服务涉及 Outlook 邮件保护服务。

### 4. 查询 NS

命令：

```cmd
nslookup -type=NS microsoft.com
```

查询结果：

```text
ns1-39.azure-dns.com
ns2-39.azure-dns.net
ns3-39.azure-dns.org
ns4-39.azure-dns.info
```

解释：

NS 记录用于查询负责域名解析的名称服务器。

本次查询发现微软使用了四个名称服务器。

### 5. 查询 TXT

命令：

```cmd
nslookup -type=TXT microsoft.com 1.1.1.1
```

查询结果中发现了 SPF 记录：

```text
v=spf1 include:_spf-a.microsoft.com
include:_spf-b.microsoft.com
include:_spf-ssg-a.msft.net
include:_spf1-meo.microsoft.com -all
```

解释：

TXT 记录可以保存域名相关的文本信息。

其中 SPF 是一种邮件安全机制，用来声明哪些服务器可以代表该域名发送邮件。

简单理解：它可以帮助接收邮件的服务器识别冒充企业域名发送邮件的行为。

## 四、遇到的问题

### 问题：为什么第一次查询的 IP 地址不一样？

当时 Clash Verge 开启了 Fake-IP 模式，查询返回了虚拟 IP。

关闭代理后重新查询，才获得了正常的公网解析结果。

**经验：查询网络信息时，要注意代理软件可能影响查询结果。**

另外，使用不同 DNS 服务器查询时，结果也可能存在差异。

## 五、今天的学习成果

通过本次实践，我学会了：

1. 使用 nslookup 查询域名信息。
2. 区分 A、AAAA、CNAME、MX、NS、TXT 六种 DNS 记录。
3. 通过 CNAME 发现微软域名解析涉及 Akamai。
4. 通过 MX 了解企业邮件接收服务。
5. 通过 NS 了解企业使用的名称服务器。
6. 通过 TXT 认识 SPF 邮件安全机制。

### 核心记忆

- A：IPv4
- AAAA：IPv6
- CNAME：域名指向域名
- MX：邮件服务器
- NS：名称服务器
- TXT：文本信息

**Day 4 完成。**

以后学习笔记就按照这个长度和难度编写：不追求记录得多，而是确保每个知识点都真正理解。