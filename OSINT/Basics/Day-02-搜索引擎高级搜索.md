|指令|  作用|示例|
|-|-|-|
|site:|限定搜索网站|site:microsoft.com|
|filetype:|搜索特定文件格式| filetype:pdf|
|intitle:|搜索标题中包含指定词语的网页|intitle:security|
|inurl:|搜索网址中包含指定词语的网页|inurl:security|
|-| 排除指定关键词| Microsoft -Xbox|



site: 指令

搜索范围就会被限制在 规定的 域名下。

site:microsoft.com Microsoft Security

搜索范围就会被限制在 microsoft.com 域名下。

其中：

site:：告诉 Google 限定网站。

microsoft.com：指定目标域名。

Microsoft Security：需要查找的内容。



filetype:指令

这个指令用于搜索特定格式的文件

site:microsoft.com filetype:pdf security

\- site:microsoft.com：限定微软官网。

\- filetype:pdf：只查找 PDF 文件。

\- security：查找与安全有关的内容。



intitle:指令

这个指令用于搜索网页标题中包含指定关键词的页面

site:microsoft.com intitle:security

\- site:microsoft.com：只搜索微软域名下的页面。

\- intitle:security：网页标题必须包含 security。



inurl:指令

这个运算符用于限制网页地址（URL）中包含指定关键词

site:microsoft.com inurl:security

搜索结果的网址中，是否能看到 security 这个词



排除关键词 -

site:microsoft.com security -azure

\- 搜索微软网站中的 Security 相关页面；

\- 排除包含 azure（云计算平台） 的搜索结果。

这一步是为了理解：OSINT 不只是找到信息，还要学会缩小搜索范围



研究一个公开组织时，可以按以下思路开展：

1\. 确定目标：研究哪个组织？

2\. 确定问题：想了解它的业务、技术、资产还是安全事件？

3\. 选择来源：官网、技术文档、监管文件、公开报告。

4\. 设计搜索条件：用搜索运算符缩小范围。

5\. 核验信息：确认发布时间、发布主体、原始来源。

6\. 形成报告：记录结论、证据和不确定性。

这比单纯收集一堆网址更有价值。


子域名
apps.microsoft.com
copilot.microsoft.com
forms.microsoft.com
wwwqa.microsoft.com
www.microsoft.com
staticview.microsoft.com
privacy.microsoft.com