# AI tools in mainland China: a troubleshooting checklist

**English** | [简体中文](README.zh-CN.md)

What to check, in order, when ChatGPT, Claude, Gemini, Cursor or GitHub Copilot won't work from mainland China: what each error means, how to find the cause in a few minutes, and how to confirm the fix.

It's written for people who work, travel or live in mainland China: expats, business travellers, remote workers and developers. It covers the network side only.

## Contents

- [Why "the VPN is on" isn't enough](#why-the-vpn-is-on-isnt-enough)
- [The 5-minute check](#the-5-minute-check)
- [What matters less than people think](#what-matters-less-than-people-think)
- [Not network problems](#not-network-problems)
- [Guides by tool](#guides-by-tool)
- [What to look for in a connection](#what-to-look-for-in-a-connection)
- [Read the provider's terms](#read-the-providers-terms)
- [Disclosure](#disclosure)
- [Contributing and license](#contributing-and-license)

## Why "the VPN is on" isn't enough

Three separate things have to be right at the same time:

1. **Reachability.** From mainland China these services are blocked on an ordinary connection. A VPN or another tunnel fixes this part, and only this part.
2. **Region.** Each provider serves a published list of countries and regions, and judges where you are by the network address your requests come from: the exit of your tunnel, not where you're sitting. Mainland China and Hong Kong are on neither OpenAI's nor Anthropic's list. Many VPNs and travel eSIMs exit in Hong Kong because it's close, which is why "the VPN is on and it still says unavailable" is so common.
3. **Path.** Every app makes its own connections. The browser can be going through the tunnel while the desktop app, the editor or the terminal goes out directly, or through a different exit.

Almost every failure is one of these three. The check below tests them in order.

## The 5-minute check

Stop at the first step that fails and fix it before moving on. Command-line versions and more detail are in [docs/network-checks.md](docs/network-checks.md).

### 1. Where does the service see you?

Open `https://chatgpt.com/cdn-cgi/trace` or `https://claude.ai/cdn-cgi/trace` in the browser you use for that service. It's a plain-text diagnostic page that [Cloudflare documents](https://developers.cloudflare.com/support/troubleshooting/general-troubleshooting/gathering-information-for-troubleshooting-sites) and serves on sites it fronts. Check two lines:

- `ip=`: the address the site receives your request from
- `loc=`: the two-letter country Cloudflare assigns to it. `CN` or `HK` will be refused by OpenAI and Anthropic

This is better than a general "what is my IP" site: if your VPN app routes some domains differently from others, the trace page goes through the same route as the service on that hostname. Gemini, Cursor and Copilot have no equivalent page; their guides cover what to use instead.

### 2. Is it the same exit every time?

Reload the trace page a few times over several minutes. If `ip=` keeps changing, and especially if `loc=` changes, your client is switching servers ("auto", "fastest" or load-balanced modes). Pick one server in a supported country and stay on it. A session that jumps between addresses is a common cause of repeated verification prompts and sign-outs.

### 3. Is the app actually using the tunnel?

Browsers follow the system proxy that most desktop VPN apps set. Many desktop apps, editors and command-line tools don't. From a terminal, run:

```sh
curl https://claude.ai/cdn-cgi/trace      # on Windows PowerShell use curl.exe
```

If it hangs or times out, the terminal isn't going through the tunnel. Either switch your VPN app to its system-wide mode (often called TUN mode or enhanced mode) or set the `HTTPS_PROXY` variable for that tool. See [network-checks.md](docs/network-checks.md#6-apps-editors-and-terminals).

### 4. Is DNS going through the tunnel?

Run the test at [dnsleaktest.com](https://www.dnsleaktest.com/) or [browserleaks.com/dns](https://browserleaks.com/dns). If the resolvers listed belong to your local Chinese network, lookups are leaking. A DNS leak doesn't tell the AI service where you are (it sees your exit address), but resolvers inside mainland China can return wrong answers for blocked domains, which shows up as connection errors that look like VPN failures.

### 5. Is IPv6 bypassing the tunnel?

Open [test-ipv6.com](https://test-ipv6.com/). If it shows an IPv6 address from your local provider while your VPN is on, your VPN is only carrying IPv4 and some connections are going around it. Turn on your VPN's IPv6 handling, or turn IPv6 off on the device while you test. Even when IPv6 does go through the tunnel, the exit's IPv6 address is a different address from its IPv4 one and can be placed in a different country by the service.

### 6. Is WebRTC exposing another address? (browser only)

Check [browserleaks.com/webrtc](https://browserleaks.com/webrtc). No provider documents using WebRTC addresses for region checks, so treat this mainly as a privacy check. It matters more for voice: OpenAI says ChatGPT Voice prefers UDP, and proxy-style VPN modes usually don't carry UDP. See [chatgpt.md](docs/chatgpt.md#voice-mode).

### 7. Is old state cached?

A tab, app or session opened before the tunnel was up can keep showing the old error. OpenAI's own [advice for unsupported-country errors](https://help.openai.com/en/articles/9131992) is to clear the browser's cache and cookies and to try a different browser or a private window. For desktop apps and editors, quit fully and reopen rather than reloading the window: connections opened before you switched can stay on the old path.

## What matters less than people think

- **Time zone, browser language, system locale, fonts.** None of the providers covered here documents using these to decide your region. Region errors follow the network address and, for Google, sometimes the account. Changing your time zone won't fix a region error. Whether these signals feed into fraud scoring isn't published; we don't know, and we don't claim it either way.
- **Trying server after server.** Each switch is a new exit. Find one that passes step 1 and keep it.
- **Clearing cookies repeatedly.** Once, after the exit is right, is enough.

## Not network problems

These are account and payment policies. This repository doesn't cover ways around them.

- **Phone verification.** Some providers require a phone number from a supported country, for example [Anthropic](https://support.claude.com/en/articles/8287232). A VPN doesn't change this.
- **Payment declined.** Usually your bank or the provider's payment policy, not your connection.
- **Account flagged or suspended.** Contact the provider's support.

Set accounts up, sign in on every device and confirm you can receive sign-in codes before you travel if you can.

## Guides by tool

| Tool | Guide | Official region list |
|---|---|---|
| ChatGPT, OpenAI API, Codex | [docs/chatgpt.md](docs/chatgpt.md) | [OpenAI supported countries](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries) |
| Claude, Claude Code, Anthropic API | [docs/claude.md](docs/claude.md) | [Anthropic supported regions](https://www.anthropic.com/supported-countries) |
| Gemini, AI Studio, Gemini API, NotebookLM | [docs/gemini.md](docs/gemini.md) | [Gemini web app](https://support.google.com/gemini/answer/13575153), [AI Studio and Gemini API](https://aistudio.google.com/docs/available-regions) |
| Cursor (now Grok Build) | [docs/cursor.md](docs/cursor.md) | [Regions and model availability](https://docs.grok.com/build/agents-window/help/security-and-privacy/regions) |
| GitHub Copilot | [docs/github-copilot.md](docs/github-copilot.md) | not region-listed; see guide |
| Checking IP, DNS, IPv6 and WebRTC | [docs/network-checks.md](docs/network-checks.md) | |

## What to look for in a connection

Any setup works if it does these four things:

- **The exit is in a country on the provider's list.** Check the list for each tool you use; they differ.
- **The exit address stays the same.** Not rotating per request or per session.
- **It covers every app you use.** For terminals and editors, that usually means a system-wide (TUN) mode.
- **Ideally, the exit isn't shared with heavy traffic.** Bot-protection systems commonly look harder at busy shared addresses. Providers don't publish their criteria.

A commercial VPN, a company VPN or a server you run yourself can all meet these. We haven't compared VPN providers and don't rank them. One option is [DopeVpn](https://dopevpn.xyz/en/), which sends traffic for AI services through dedicated exits in Japan and keeps each account on the same exit.

The rules on VPN use in mainland China, and your employer's IT policy, are for you to check. Nothing here is legal advice.

## Read the provider's terms

A tunnel changes your network path, not the provider's terms. OpenAI's [supported countries page](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries) says: "Accessing or offering access to our services outside of the countries and territories listed below may result in your account being blocked or suspended." Anthropic's [phone verification article](https://support.claude.com/en/articles/8287232) says: "Only users physically located in one of our supported locations can create and use Claude accounts." Read the terms that apply to you before relying on anything here.

## Disclosure

This repository is maintained by the DopeVpn team. We sell a commercial VPN, so we have an interest in this topic. The steps here work with any connection that meets the criteria above, and our own service is mentioned in one line, in "What to look for in a connection".

Error messages are quoted only when we found them in an official source or a public report, linked next to the quote. Otherwise they're described in plain words. Provider rules and app wording change often; each page says when it was last checked. If something is out of date, please open an issue or a pull request.

## Contributing and license

New errors, corrections and other languages are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Text is licensed under [CC BY 4.0](LICENSE). Product names belong to their owners and are used only to identify those products.

*Last checked: December 2026.*
