# Day 8：HTTP 基础与响应头分析

## 一、学习目标

理解 HTTP 请求与响应的基本过程，认识常见状态码、请求头和响应头，并学会从 HTTP 信息中提取网站运行线索。

## 二、HTTP 请求与响应

HTTP 是客户端与服务器之间交换数据的通信协议。

- Request（请求）：客户端向服务器发送访问请求。
- Response（响应）：服务器处理请求后返回结果。

### 1. 常见 HTTP 状态码

| 状态码 | 含义 |
|---|---|
| 200 OK | 请求成功 |
| 301 Moved Permanently | 永久重定向 |
| 302 Found | 临时重定向 |
| 403 Forbidden | 服务器拒绝此次请求 |
| 404 Not Found | 请求的资源未找到 |
| 500 Internal Server Error | 服务器处理请求时发生内部错误 |

注意：403 不代表资源不存在，404 也不代表整个网站瘫痪。

### 2. HTTP 重定向

实际实验中，访问 `apps.microsoft.com` 时得到：

```http
HTTP/1.1 302 Found
Location: /?hl=en-US&gl=CN
```

解释：

- 302：服务器要求客户端临时转到其他地址。
- Location：提供新的目标地址。
- curl -L：自动跟随重定向。

使用以下命令查看重定向过程：

```powershell
curl.exe -v -L https://apps.microsoft.com -o NUL
```

实际结果：

```text
第一次请求：302 Found
第二次请求：200 OK
```

说明第一次请求触发了重定向，curl 随后访问新地址，最终请求成功。

## 三、HTTP 请求头（Request Headers）

请求头用于向服务器提供请求相关的信息。

之前实验中观察到：

```http
GET / HTTP/1.1
Host: apps.microsoft.com
User-Agent: curl/8.23.0
Accept: */*
```

常见字段：

| 字段 | 作用 |
|---|---|
| Host | 指定请求的域名 |
| User-Agent | 声明客户端使用的程序 |
| Accept | 告诉服务器客户端希望接收的数据格式 |

例如：

```http
Accept: application/json
```

表示客户端希望接收 JSON 格式的数据。

## 四、HTTP 响应头（Response Headers）

响应头用于告诉客户端服务器返回内容的相关信息。

### 1. Content-Type

表示服务器声明的响应数据格式。

例如：

```http
Content-Type: application/json
```

表示返回的数据格式是 JSON。

常见类型：

- `application/json`：JSON 数据。
- `text/html`：HTML 网页。
- `text/plain`：普通文本。

注意：数据格式正确，不代表数据内容真实。

### 2. Accept 与 Content-Type 的区别

- Accept：客户端希望接收什么格式。
- Content-Type：发送方声明实际发送的数据格式。

例如：

```http
Accept: application/json
```

但服务器返回：

```http
Content-Type: text/html
```

说明客户端希望接收 JSON，但服务器实际返回 HTML。

### 3. Cache-Control

用于控制响应内容的缓存行为。

常见指令：

| 指令 | 含义 |
|---|---|
| max-age=600 | 缓存新鲜期为 600 秒 |
| no-store | 不应存储响应 |
| no-cache | 可以存储，但使用前必须重新验证 |
| public | 允许公共缓存存储 |

实际实验中观察到：

```http
Cache-Control: public, max-age=3600
```

表示响应允许公共缓存存储，新鲜期为 3600 秒（1 小时）。

注意：缓存新鲜期不等于网站更新周期。

### 4. X-Cache

用于反映缓存系统的处理结果。

之前实验中观察到：

```http
X-Cache: TCP_HIT
X-Cache-Info: L1_T2
```

解释：

- TCP_HIT：请求经过的缓存系统命中了缓存。
- TCP_MISS：通常表示缓存未命中。
- X-Cache-Info：缓存系统提供的附加信息，具体含义取决于服务商实现。

注意：TCP_HIT 不代表命中的是电脑本地缓存，也不能单凭它判断源站是否参与过请求。

## 五、实际实验记录

### 1. 查看响应头

执行：

```powershell
curl.exe -I https://apps.microsoft.com
```

得到：

```http
HTTP/1.1 403 Forbidden
Cache-Control: no-store
X-Cache: CONFIG_NOCACHE
```

说明：这次 HEAD 请求被服务器拒绝，不能据此判断网站无法正常访问。

### 2. 查看 GET 请求结果

执行：

```powershell
curl.exe -v -L https://apps.microsoft.com -o NUL
```

观察到：

```text
第一次请求：302 Found
第二次请求：200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: public, max-age=3600
X-Cache: TCP_HIT
```

说明：

1. 第一次请求触发临时重定向。
2. curl 自动跟随 Location 提供的新地址。
3. 第二次请求成功，服务器返回 HTML 网页。
4. 响应头显示缓存系统命中。

重要区别：HEAD 请求返回 403，而 GET 请求经过重定向后返回 200。两者不能混为一谈。

## 六、学习总结

本次学习掌握了以下基础知识：

1. HTTP 请求与响应的基本过程。
2. 常见 HTTP 状态码及其含义。
3. 302 重定向与 Location 的作用。
4. Host、User-Agent、Accept 等请求头。
5. Content-Type、Cache-Control、X-Cache 等响应头。
6. 浏览器缓存与 CDN 缓存的区别。

### 核心认识

HTTP 响应可以帮助我们了解网站如何处理请求、返回什么格式的数据，以及缓存系统如何工作。

但是，HTTP 状态码和响应头不能单独证明数据内容真实可信。

进行 OSINT 调查时，需要区分：

- 观察到的事实：实际获取到的信息。
- 合理推测：根据已有证据得出的可能解释。
- 无法确认的内容：当前证据不足以支持的结论。

**学习原则：获取信息只是第一步，理解信息的含义和证据边界更加重要。**