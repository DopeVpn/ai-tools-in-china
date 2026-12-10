# 在中国大陆使用 AI 工具：排障清单

[English](README.md) | **简体中文**

ChatGPT、Claude、Gemini、Cursor、GitHub Copilot 在中国大陆用不了时，该按什么顺序查：每种报错是什么意思，怎样在几分钟内定位原因，以及怎样确认真的修好了。

写给在中国大陆工作、出差、旅行或长住的人：外籍人士、商务出行者、远程工作者和开发者。只讲网络这一层。

## 目录

- [为什么“VPN 开着”还不够](#为什么vpn-开着还不够)
- [5 分钟排查](#5-分钟排查)
- [被高估的因素](#被高估的因素)
- [不属于网络问题的情况](#不属于网络问题的情况)
- [各工具指南](#各工具指南)
- [选连接方案看什么](#选连接方案看什么)
- [先读服务商条款](#先读服务商条款)
- [披露](#披露)
- [参与和许可](#参与和许可)

## 为什么“VPN 开着”还不够

要同时满足三件事：

1. **连得上。** 在中国大陆的普通网络下，这些服务都被屏蔽。VPN 或其他隧道解决的就是这一件，也只解决这一件。
2. **地区对。** 每家服务商只在自己公布的国家和地区名单内提供服务，并且按请求到达时的网络地址判断你在哪：看的是隧道的出口，不是你人坐在哪里。中国大陆和香港都不在 OpenAI 和 Anthropic 的名单上。不少 VPN 服务器和旅行 eSIM 因为离得近而从香港出去，所以“VPN 开着还提示不可用”才这么常见。
3. **路径对。** 每个程序都自己建立连接。浏览器走了隧道，桌面 App、编辑器或终端却可能直接出去，或者走了另一个出口。

几乎所有故障都落在这三件里。下面的检查按顺序逐一排除。

## 5 分钟排查

碰到第一项不通过就先把它修好，再往下走。命令行做法和更多细节见 [docs/network-checks.md](docs/network-checks.md)（各篇指南目前只有英文版）。

### 1. 服务商看到你在哪？

在你平时用这个服务的浏览器里打开 `https://chatgpt.com/cdn-cgi/trace` 或 `https://claude.ai/cdn-cgi/trace`。这是 Cloudflare 在它托管的网站上提供的纯文本诊断页（[Cloudflare 文档](https://developers.cloudflare.com/support/troubleshooting/general-troubleshooting/gathering-information-for-troubleshooting-sites)里有说明）。看两行：

- `ip=`：网站收到你的请求时，请求来自哪个地址
- `loc=`：Cloudflare 给这个地址判定的两位国家代码。`CN` 或 `HK` 会被 OpenAI 和 Anthropic 拒绝

这比一般的“查我的 IP”网站更准：如果你的 VPN 客户端按域名分流，trace 页和服务本身是同一个域名，走的是同一条规则。Gemini、Cursor 和 Copilot 没有对应的页面，各自的指南里写了替代办法。

### 2. 每次都是同一个出口吗？

隔几分钟刷新几次 trace 页。如果 `ip=` 一直在变，尤其是 `loc=` 也跟着变，说明客户端在自动切换服务器（“自动选择”“最快线路”“负载均衡”之类的模式）。选一个位于支持地区的服务器，固定用它。会话中途换地址，是反复弹验证、自动退出登录的常见原因。

### 3. 这个程序真的走了隧道吗？

大多数桌面 VPN 客户端靠设置系统代理工作，浏览器会跟着走，但很多桌面 App、编辑器和命令行工具不会。在终端里运行：

```sh
curl https://claude.ai/cdn-cgi/trace      # Windows PowerShell 里请输入 curl.exe
```

卡住或超时，就说明终端没走隧道。办法有两个：把 VPN 客户端切到全局接管模式（常叫 TUN 模式或增强模式），或者给这个工具设置 `HTTPS_PROXY` 环境变量。见 [network-checks.md](docs/network-checks.md#6-apps-editors-and-terminals)。

### 4. DNS 走隧道了吗？

用 [dnsleaktest.com](https://www.dnsleaktest.com/) 或 [browserleaks.com/dns](https://browserleaks.com/dns) 测一下。列出的解析器如果属于你本地的中国网络，说明 DNS 查询漏在了隧道外面。DNS 泄露本身不会让 AI 服务知道你在哪（它看的是出口地址），但中国大陆境内的解析器对被屏蔽的域名可能返回错误结果，表现成连接报错，看上去很像 VPN 坏了。

### 5. IPv6 绕开隧道了吗？

打开 [test-ipv6.com](https://test-ipv6.com/)。VPN 开着却显示一个本地运营商的 IPv6 地址，说明 VPN 只接管了 IPv4，一部分连接从旁边绕了出去。打开 VPN 客户端里的 IPv6 选项，或者测试期间先在设备上关掉 IPv6。即使 IPv6 也走了隧道，出口的 IPv6 和 IPv4 也是两个不同的地址，服务商可能把它们判到不同的国家。

### 6. WebRTC 暴露了别的地址吗？（只针对浏览器）

用 [browserleaks.com/webrtc](https://browserleaks.com/webrtc) 检查。没有哪家服务商公开说过用 WebRTC 地址判断地区，所以这一项主要是隐私检查。和它关系更大的是语音：OpenAI 说 ChatGPT 语音优先走 UDP，而代理类的 VPN 模式通常不转发 UDP。详见 [chatgpt.md](docs/chatgpt.md#voice-mode)。

### 7. 有没有旧状态残留？

在隧道连上之前打开的标签页、App 或会话，可能一直显示之前的报错。OpenAI 针对“不支持的国家”报错给出的[官方建议](https://help.openai.com/en/articles/9131992)是：清除浏览器缓存和 Cookie，换一个浏览器或用无痕窗口试试。桌面 App 和编辑器要彻底退出再打开，不要只刷新窗口：切换之前建立的连接可能还留在旧路径上。

## 被高估的因素

- **时区、浏览器语言、系统区域、字体。** 本仓库涉及的服务商都没有公开说用这些来判断地区。地区报错跟的是网络地址，Google 有时还跟账号走。改时区修不好地区报错。这些信号会不会进入风控评分，没有公开资料，我们不知道，也不做任何一方的断言。
- **一个接一个地换服务器。** 每换一次就是一个新出口。找到一个能通过第 1 步的，就固定用它。
- **反复清 Cookie。** 出口确认没问题之后清一次就够了。

## 不属于网络问题的情况

下面这些是账号和付款政策，本仓库不提供绕过的办法：

- **手机号验证。** 有的服务商要求使用支持地区的手机号，比如 [Anthropic](https://support.claude.com/en/articles/8287232)。VPN 改变不了这一点。
- **付款失败。** 通常是发卡银行或服务商的付款政策，与网络无关。
- **账号被标记或停用。** 请联系服务商客服。

如果可以，出发前就把账号建好，在每台设备上登录一遍，并确认能收到登录验证码。

## 各工具指南

| 工具 | 指南（英文） | 官方地区名单 |
|---|---|---|
| ChatGPT、OpenAI API、Codex | [docs/chatgpt.md](docs/chatgpt.md) | [OpenAI 支持的国家和地区](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries) |
| Claude、Claude Code、Anthropic API | [docs/claude.md](docs/claude.md) | [Anthropic 支持地区](https://www.anthropic.com/supported-countries) |
| Gemini、AI Studio、Gemini API、NotebookLM | [docs/gemini.md](docs/gemini.md) | [Gemini 网页版](https://support.google.com/gemini/answer/13575153)、[AI Studio 与 Gemini API](https://aistudio.google.com/docs/available-regions) |
| Cursor（现已更名为 Grok Build） | [docs/cursor.md](docs/cursor.md) | [地区与模型可用性](https://docs.grok.com/build/agents-window/help/security-and-privacy/regions) |
| GitHub Copilot | [docs/github-copilot.md](docs/github-copilot.md) | 没有按国家列出，见指南 |
| 自查出口 IP、DNS、IPv6、WebRTC | [docs/network-checks.md](docs/network-checks.md) | |

## 选连接方案看什么

满足下面四点的方案都可以：

- **出口所在国家在服务商名单上。** 你用的每个工具都要对一下名单，各家并不一样。
- **出口地址固定不变。** 不是每次请求或每次会话轮换。
- **覆盖你用的所有程序。** 终端和编辑器通常需要全局接管（TUN）模式。
- **最好不和大流量共用同一个出口。** 防机器人系统普遍会更仔细地审查多人共用的繁忙地址，具体标准各家都不公开。

商业 VPN、公司 VPN 或自建服务器都能做到。我们没有横向比较过各家 VPN，也不做排名。其中一个选项是 [DopeVpn](https://dopevpn.xyz/en/)：它把 AI 服务的流量送到位于日本的专用出口，并让每个账号固定走同一个出口。

中国大陆关于 VPN 使用的相关规定、以及你雇主的 IT 政策，请自行确认。本仓库不构成法律意见。

## 先读服务商条款

隧道改变的是网络路径，改变不了服务商的条款。OpenAI 的[支持国家页面](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries)写道：“Accessing or offering access to our services outside of the countries and territories listed below may result in your account being blocked or suspended.”（大意：在名单以外的国家和地区访问或提供访问，可能导致账号被封禁或停用。）Anthropic 的[手机号验证说明](https://support.claude.com/en/articles/8287232)写道：“Only users physically located in one of our supported locations can create and use Claude accounts.”（大意：只有身处支持地区的用户才能创建和使用 Claude 账号。）依赖本仓库的任何内容之前，请先读适用于你的条款。

## 披露

本仓库由 DopeVpn 团队维护。我们经营商业 VPN，和这个话题有利益关系。这里的步骤适用于任何满足上述条件的连接，我们自己的服务只在“选连接方案看什么”里出现一句。

报错原文只在我们能在官方来源或公开报告里找到时才引用，并在旁边附上链接；找不到的就用文字描述。服务商的规则和界面措辞经常变化，每一页都注明了核对时间。发现过时的地方，欢迎提 issue 或 pull request。

## 参与和许可

欢迎补充新的报错、纠正错误或翻译成其他语言，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

文字内容采用 [CC BY 4.0](LICENSE) 许可。文中的产品名称归各自所有者，仅用于指明相应产品。

*最后核对：2026 年 12 月。*
