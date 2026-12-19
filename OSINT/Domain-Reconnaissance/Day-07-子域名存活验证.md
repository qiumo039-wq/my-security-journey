# Day 7：子域名存活验证（Subdomain Verification）

## 一、学习目标
对 Day 6 收集到的子域名进行验证，判断域名是否能够正常解析、建立网络连接和访问网页。

## 二、使用工具
- `nslookup`：查询域名对应的 IP 地址。
- `Test-NetConnection`：测试目标端口能否建立 TCP 连接。
- 浏览器：检查网页能否正常加载。

## 三、实际操作
### 1. DNS 解析查询
执行命令：
nslookup apps.microsoft.com

查询结果：

非权威应答:
名称: mr-z01.tm-azurefd.net
Addresses:
  2603:1061:14:186::1
  150.171.110.108

Aliases:
  apps.microsoft.com
  web-store-eyfkgzgudfgwftdc.z01.azurefd.net
```

结果解释：
- `apps.microsoft.com`：查询的目标域名。
- `Aliases`：域名对应的别名。
- `mr-z01.tm-azurefd.net`：最终解析到的主机名。
- `150.171.110.108`：IPv4 地址。
- `2603:1061:14:186::1`：IPv6 地址。

结论：该域名能够正常进行 DNS 解析。

### 2. 测试 443 端口
执行命令：
Test-NetConnection apps.microsoft.com -Port 443

关键结果：
RemotePort       : 443
TcpTestSucceeded : True
结果解释：

- `443`：HTTPS 常用端口。
- `True`：TCP 连接成功。
- `RemoteAddress`：实际连接到的目标 IP 地址。

结论：电脑能够与目标服务器建立 TCP 连接。
### 3. 浏览器访问
打开：
https://apps.microsoft.com

实验结果：网页能够正常加载。

结论：本次浏览器访问成功。

## 四、学习成果

掌握了三种验证方式：
1. DNS 查询：检查域名能否解析。
2. TCP 测试：检查目标端口能否连接。
3. 浏览器访问：检查网页能否正常加载。

## 五、核心记忆
- DNS 解析成功，不代表网站一定能访问。
- TCP 连接成功，不代表 HTTPS 一定正常。
- 浏览器能够正常加载，说明本次访问链路可用。
- 一次测试成功，不代表网站始终稳定。

**Day 7：完成子域名存活验证。**