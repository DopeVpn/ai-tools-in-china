# Network checks: exit IP, DNS, IPv6 and WebRTC

[Back to the checklist](../README.md)

These checks show what a service actually sees when your request arrives. Every test site listed here is public and needs no account. They work by looking at your connection, so they see your IP address.

On Windows PowerShell 5.1, `curl` is an alias for a different command. Type `curl.exe` instead.

## 1. Exit IP and location

**In the browser:**

- [ipinfo.io](https://ipinfo.io/): your address, city, country and `org` (the network that owns the address)
- [browserleaks.com/ip](https://browserleaks.com/ip): address, provider, location, plus an IPv6 section
- [ipleak.net](https://ipleak.net/): address, provider, plus DNS and WebRTC results on the same page

**As a specific service sees you.** OpenAI's and Anthropic's sites are served through Cloudflare, which answers a plain-text diagnostic path, `/cdn-cgi/trace`, on the sites it fronts ([Cloudflare's description](https://developers.cloudflare.com/support/troubleshooting/general-troubleshooting/gathering-information-for-troubleshooting-sites)). Because it's on the same hostname as the service, it follows the same route through your VPN app's rules:

| What you're testing | Open or `curl` |
|---|---|
| ChatGPT in the browser or app | `https://chatgpt.com/cdn-cgi/trace` |
| OpenAI API, SDKs | `https://api.openai.com/cdn-cgi/trace` |
| Claude in the browser or app | `https://claude.ai/cdn-cgi/trace` |
| Anthropic API, Claude Code | `https://api.anthropic.com/cdn-cgi/trace` |

Read the `ip=` and `loc=` lines. `loc=` is a two-letter country code. Compare it with the provider's list (links in the [README](../README.md#guides-by-tool)).

**From a terminal:**

```sh
curl https://ipinfo.io/json
curl https://api.anthropic.com/cdn-cgi/trace
```

**What to look for:**

- The country is on the provider's list. `CN` and `HK` are not on OpenAI's or Anthropic's.
- The `org` field tells you who owns the address. Most VPN and cloud exits belong to hosting companies; home and mobile connections belong to consumer internet providers.
- Location databases disagree with each other. Cloudflare's `loc=`, ipinfo and the AI provider can each place the same address differently. Google is the case where this bites most often; see [gemini.md](gemini.md).

## 2. Does the exit stay the same?

Run this for five minutes and watch whether `ip=` or `loc=` change:

```sh
for i in 1 2 3 4 5; do curl -s https://claude.ai/cdn-cgi/trace | grep -E '^(ip|loc)='; sleep 60; done
```

```powershell
1..5 | ForEach-Object { curl.exe -s https://claude.ai/cdn-cgi/trace | Select-String '^(ip|loc)='; Start-Sleep 60 }
```

Then compare the browser, the desktop app and the terminal. All three should report the same `ip=`. If they don't, some of your traffic is taking a different route; see section 6.

## 3. DNS leaks

**Test:** [dnsleaktest.com](https://www.dnsleaktest.com/), [browserleaks.com/dns](https://browserleaks.com/dns) or the DNS section of [ipleak.net](https://ipleak.net/).

**Read it:** the page lists the resolvers that answered your lookups and who runs them. If they belong to your local Chinese network rather than your VPN or a public resolver reached through it, lookups are going outside the tunnel.

**Why it matters for AI tools:** a DNS leak doesn't tell ChatGPT or Claude where you are; they see your exit address. But resolvers inside mainland China can give wrong answers for blocked domains, which looks like "the VPN connects but the site won't load". Some services also choose which server to send you to based on where the lookup came from.

**Fixes:**

- Use your VPN app's system-wide (TUN) mode with its DNS handling turned on. The setting name varies by app.
- Browsers with "secure DNS" (DNS over HTTPS) turned on do their own lookups, so a browser test and a system test can show different resolvers. If results disagree, test both ways.
- To see which resolvers the system is set to use: `ipconfig /all` on Windows, `scutil --dns` on macOS, `/etc/resolv.conf` on most Linux systems.
- After a VPN disconnects, some apps keep its DNS settings until fully restarted. The docs for Cursor (now Grok Build) say so explicitly ([source](https://docs.grok.com/build/agents-window/help/troubleshooting/network)).
- If you point curl at a SOCKS proxy, use `socks5h://` rather than `socks5://` so the proxy resolves the name, not your local resolver.

## 4. IPv6

**Test:** [test-ipv6.com](https://test-ipv6.com/), or from a terminal:

```sh
curl https://api.ipify.org     # IPv4 only
curl https://api6.ipify.org    # IPv6 only
```

Look up each address at `https://ipinfo.io/<address>`.

**Read it:**

- The IPv6 request fails: there's no IPv6 path. Nothing to fix.
- The IPv6 address belongs to your local provider while the VPN is on: your VPN only carries IPv4, and any app that prefers IPv6 goes around it.
- Both addresses belong to the exit: fine, but check that both are placed in a supported country. They're different addresses, and a service can place them differently.

**Fixes:**

- Turn on your VPN app's IPv6 option (or its "block IPv6" option, if that's what it offers).
- Or turn IPv6 off on the device while you test:
  - Windows: network adapter properties, untick "Internet Protocol Version 6 (TCP/IPv6)"
  - macOS: `networksetup -setv6off Wi-Fi` (undo with `networksetup -setv6automatic Wi-Fi`; the service name may differ)
  - Linux: `sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1` (lasts until reboot)

## 5. WebRTC

**Test:** [browserleaks.com/webrtc](https://browserleaks.com/webrtc) or the WebRTC section of [ipleak.net](https://ipleak.net/).

**Read it:** if the public address WebRTC reports differs from your exit address, the browser is exposing it. Local addresses (192.168.x.x, 10.x.x.x) or random `.local` names are normal.

**Why it matters for AI tools:** no provider documents using WebRTC addresses for region checks, so this is mainly about privacy. The practical link is voice: OpenAI says ChatGPT Voice prefers UDP, which proxy-style VPN modes usually don't carry. See [chatgpt.md](chatgpt.md#voice-mode).

**Fixes:**

- TUN mode carries UDP if your VPN protocol supports it.
- Firefox: in `about:config`, set `media.peerconnection.enabled` to `false`. Chrome: Google's "WebRTC Network Limiter" extension. Both are the methods [BrowserLeaks](https://browserleaks.com/webrtc) lists. Turning WebRTC off also breaks voice and video calls in that browser.

## 6. Apps, editors and terminals

Desktop VPN apps usually offer two ways of working:

- **System proxy mode.** The app sets a proxy address in your operating system's settings. Browsers and many apps use it. Terminals, most command-line tools, background services and some editors don't.
- **System-wide mode**, often called TUN mode, enhanced mode or VPN mode. Every program's traffic goes into the tunnel, including UDP. Usually needs administrator rights.

If a tool works in the browser and not elsewhere, switch to system-wide mode first. If you can't, set the proxy variables in the terminal before starting the tool:

```sh
export HTTPS_PROXY=http://127.0.0.1:<port>      # macOS / Linux
export HTTP_PROXY=http://127.0.0.1:<port>
```

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:<port>"    # Windows PowerShell
$env:HTTP_PROXY  = "http://127.0.0.1:<port>"
```

- `<port>` is the local HTTP proxy port shown in your VPN app's settings.
- Use an `http://` address. Claude Code [doesn't support SOCKS proxies](https://code.claude.com/docs/en/network-config), and GitHub Copilot [doesn't support proxy URLs that start with `https://`](https://docs.github.com/en/copilot/concepts/network-settings).
- The variables apply only to programs started from that window afterwards. Tools started by an editor, a background service or a scheduled job don't see them.
- Git has its own setting: `git config --global http.proxy http://127.0.0.1:<port>` (remove it with `git config --global --unset http.proxy`).

**Verify** from the same window: `curl https://api.anthropic.com/cdn-cgi/trace` should return straight away with a supported `loc=`.

## Summary

| Check | Healthy | Problem |
|---|---|---|
| Exit location | Country on the provider's list | `CN`, `HK`, or another unlisted country |
| Stability | Same `ip=` over time and across apps | Changes between reloads or between apps |
| DNS | Resolvers reached through the tunnel | Your local Chinese network's resolvers |
| IPv6 | No IPv6, or IPv6 via the exit | Local provider's IPv6 address |
| WebRTC | Only local or `.local` addresses, or the exit | A different public address |
| Terminal | Trace returns with a supported `loc=` | Hangs or times out |

*Last checked: December 2026.*
