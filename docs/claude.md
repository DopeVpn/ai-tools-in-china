# Claude, Claude Code and the Anthropic API

[Back to the checklist](../README.md) · Official lists: [Supported Regions Policy](https://www.anthropic.com/supported-countries) and [Where can I access Claude?](https://support.claude.com/en/articles/8461763-supported-countries)

Mainland China, Hong Kong and Macau are not on Anthropic's list (checked December 2026). The same list covers the Claude apps, claude.ai and the API.

## Quick reference

| You see | Most likely cause | Go to |
|---|---|---|
| "App unavailable in region" | Exit in an unsupported place, or changing | Fix steps 1 and 2 |
| A blank page in claude.ai or the desktop app | Asset hosts on another route | Step 3 |
| "couldn't verify your browser" or "Incompatible browser extension or network configuration" at sign-in | `hcaptcha.com` or `challenges.cloudflare.com` not reachable | Step 3 |
| Claude Code: `Request blocked before it reached Anthropic's API (HTTP 403)` | Terminal's exit unsupported, or proxy misconfigured | Steps 1 and 4 |
| Claude Code can't connect while the browser works | Terminal not on the tunnel, or a SOCKS proxy | Step 4 |
| Foreground Claude Code works, background agents don't | Proxy variables only in your shell | Step 5 |

## What you might see

- **claude.ai sends you to a page headed "App unavailable in region"**, saying "Unfortunately, Claude is only available in certain regions right now." ([the page](https://claude.com/app-unavailable-in-region))
- **Claude Code:** `API Error: Request blocked before it reached Anthropic's API (HTTP 403)`. Claude Code's [error reference](https://code.claude.com/docs/en/errors) points to two causes for this one: proxy configuration, or a region not on the supported list.
- **Claude Code:** `Unable to connect to Anthropic services` during first-run setup, or `Unable to connect to API`, or `Couldn't connect through your proxy` (all listed in the same error reference).
- **Sign-in fails in the browser** with a "couldn't verify your browser" message, or a check that shows "Incompatible browser extension or network configuration". Anthropic's [network requirements](https://code.claude.com/docs/en/network-config) say these happen when `hcaptcha.com` or `challenges.cloudflare.com` can't be reached.
- **claude.ai or the desktop app shows a blank page.** The same docs say that allowing `claude.ai` while blocking its asset hosts "produces a blank page rather than an error".
- **The browser works and Claude Code doesn't.**

## Why

1. **The exit is in an unsupported place.** Hong Kong is the usual one: it's close to the mainland, so VPN servers and travel eSIMs often exit there.
2. **The exit keeps changing** between requests or during a session.
3. **Some Claude domains take a different route.** With domain-based rules, the page can load while the sign-in check, assets or attachments go another way. That produces the blank page and sign-in errors above.
4. **Claude Code isn't using the tunnel.** It runs in a terminal, and terminals don't read the system proxy most desktop VPN apps set.
5. **Claude Code is pointed at a proxy it can't use.** Its docs say plainly: "Claude Code does not support SOCKS proxies."
6. **Background sessions don't see your shell variables.** Claude Code's docs explain that background agents run under a separate supervisor process that may not have the proxy variables you exported in your terminal.

## Fix, in order

1. **Check where Anthropic sees you.** Open `https://claude.ai/cdn-cgi/trace` in your browser, and run `curl https://api.anthropic.com/cdn-cgi/trace` in the terminal where you use Claude Code (`curl.exe` on Windows PowerShell). Both `loc=` lines must be a country on the list, and both `ip=` lines should match.
2. **Hold one exit.** Turn off automatic server switching. Reload the trace a few times to confirm `ip=` stays the same.
3. **Keep all Claude domains on the same route.** The hosts Anthropic documents include `claude.ai`, `claude.com` (sign-in), `platform.claude.com`, `api.anthropic.com`, `assets-proxy.anthropic.com`, `*.claudeusercontent.com`, `*.claudemcpcontent.com`, `hcaptcha.com` and `challenges.cloudflare.com` ([source](https://code.claude.com/docs/en/network-config#network-access-requirements)). A maintained list is [`data/anthropic` in v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/blob/master/data/anthropic).
4. **Get Claude Code onto the tunnel.** Either:
   - switch your VPN app to system-wide (TUN) mode, which covers every terminal, editor and background process; or
   - set the proxy variable before starting Claude Code. Use the local HTTP port from your VPN app and write it as a full URL:

     ```sh
     export HTTPS_PROXY=http://127.0.0.1:<port>
     claude
     ```

     Variables are read once at startup, so restart Claude Code after changing them.
5. **For background agents and sessions started from the desktop app,** put the variable in the `env` block of `~/.claude/settings.json` instead of your shell. Anthropic's docs recommend settings over shell exports for this reason:

   ```json
   {
     "env": {
       "HTTPS_PROXY": "http://127.0.0.1:<port>"
     }
   }
   ```

6. **Sign in again once the exit is right.** Use a private window if claude.ai still shows the old error.

## How to confirm it's fixed

- `https://claude.ai/cdn-cgi/trace` shows a supported `loc=` and the same `ip=` over several reloads.
- claude.ai loads, a new conversation gets a reply, and a small attachment uploads.
- In Claude Code, run `/status`. If you're using proxy variables, the **Proxy** row should show your proxy URL; Claude Code marks a value it can't parse as invalid there. For more detail, start it with `claude --debug`; the log is written under `~/.claude/debug/`.
- Send a short prompt from Claude Code and get an answer.

## Phone verification and payment

Anthropic's [phone verification article](https://support.claude.com/en/articles/8287232) says: "We also require a phone number from a supported location to create an account, and there isn't a way to skip this step." That's account policy, not a network problem, and this guide doesn't cover ways around it. If you can, create the account and sign in on every device before you travel.

## Terms

The same article says: "Only users physically located in one of our supported locations can create and use Claude accounts." The [Supported Regions Policy](https://www.anthropic.com/supported-countries) also covers use by organisations incorporated or headquartered in, or majority-owned or controlled from, unsupported regions. A tunnel changes your network path, not these terms. Read them before relying on this guide.

*Last checked: December 2026.*
