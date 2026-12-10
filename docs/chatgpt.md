# ChatGPT, the OpenAI API and Codex

[Back to the checklist](../README.md) · Official list: [ChatGPT and OpenAI API supported countries and territories](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries)

Mainland China and Hong Kong are not on OpenAI's list (checked December 2026). Your exit has to be somewhere that is.

## Quick reference

| You see | Most likely cause | Go to |
|---|---|---|
| Unsupported-country message, or an API 403 about country or region | Exit in an unsupported place, or old state | Fix steps 1 and 4 |
| A verification check that never finishes | Exit changing or being challenged, or `challenges.cloudflare.com` on another route | Steps 2, 3 and 5 |
| Chat loads but file uploads fail | `oaiusercontent.com` on another route | Step 3 |
| Text works, voice drops or sounds poor | UDP not carried by the tunnel | [Voice mode](#voice-mode) |
| Browser works, desktop app or Codex doesn't | App or terminal not on the tunnel | Step 6 and [Codex](#codex) |

## What you might see

- **An unsupported-country error.** OpenAI's help center calls it "an unsupported-country error" without quoting the text. Older reports on OpenAI's forum give it as `OpenAI's services are not available in your country. (error=unsupported_country)` ([2023 thread](https://community.openai.com/t/openais-services-are-not-available-in-your-country-error-unsupported-country/107961)). Current wording may differ.
- **From the API:** OpenAI's [error-code reference](https://developers.openai.com/api/docs/guides/error-codes) lists `403 - Country, region, or territory not supported`, with the cause "You are accessing the API from an unsupported country, region, or territory."
- **"Unable to load site"**, followed by "Please try again later. If you are using a VPN, try turning it off. Check the status page for information on outages." (as quoted on [OpenAI's community forum](https://community.openai.com/t/unable-to-load-site-chatgpt/738457), May 2024). Check [status.openai.com](https://status.openai.com/) first; if there's no outage, work through the steps below.
- **A Cloudflare human-verification check that never finishes**, or an "Access denied" page with Cloudflare error 1020. Cloudflare describes 1020 as: "A security rule with a Block action matched the request" ([Cloudflare docs](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1020/)).
- **Chat works, but file uploads fail**, voice drops, or Codex sessions stall.
- **The browser works, the desktop app or Codex CLI doesn't.**

## Why

1. **The exit is in an unsupported place.** Hong Kong is the usual one.
2. **The exit keeps changing.** "Auto" or "fastest server" modes can move you between countries mid-session.
3. **Some OpenAI hostnames take a different route.** If your VPN app routes by domain, the page can load through one exit while sign-in, uploads or the verification check go through another, or none. OpenAI's [network recommendations](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) list the domains ChatGPT needs, including `chatgpt.com`, `openai.com`, `oaistatic.com`, `oaiusercontent.com`, `auth.openai.com` and `challenges.cloudflare.com`.
4. **The exit address is being challenged.** Bot protection commonly looks harder at addresses shared by many users. OpenAI doesn't publish its criteria.
5. **Old state.** OpenAI notes that "You may see an unsupported-country error even when you are in a supported country or region." and that "This can happen after you use your device to connect to the internet in an unsupported region and then return home." ([source](https://help.openai.com/en/articles/9131992)). A session started before the tunnel was up can behave the same way.
6. **The app or terminal isn't using the tunnel.** See [network-checks.md](network-checks.md#6-apps-editors-and-terminals).

## Fix, in order

1. **Check where OpenAI sees you.** Open `https://chatgpt.com/cdn-cgi/trace`. The `loc=` line must be a country on OpenAI's list. If it says `HK` or `CN`, change the exit first; nothing else below will help until this is right.
2. **Hold one exit.** Turn off automatic server switching and pick one server in a supported country. Reload the trace page a few times to confirm `ip=` stays the same.
3. **Keep all OpenAI domains on the same route.** If your VPN app uses domain rules, send every domain on OpenAI's list through that exit, not just `chatgpt.com`. A maintained list is [`data/openai` in v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/blob/master/data/openai).
4. **Clear old state.** OpenAI's advice: "Clear your browser's cache and cookies." and "Try a different browser or an incognito window." ([source](https://help.openai.com/en/articles/9131992)). On a phone, force-quit the app after changing the VPN.
5. **If the verification check still loops:**
   - Try a browser profile with no extensions. Script and content blockers can stop the check from finishing.
   - Make sure `challenges.cloudflare.com` goes through the tunnel. It's on OpenAI's list.
   - If it loops in every browser with a correct, steady exit, the exit address itself is probably being challenged. Move to a different exit in a supported country, then stay on it.
6. **Desktop app, Codex CLI and SDKs:** switch your VPN app to system-wide (TUN) mode, or set `HTTPS_PROXY` in the terminal before starting the tool. Then run `curl https://api.openai.com/cdn-cgi/trace` from that terminal and check `loc=`.

## Voice mode

OpenAI's [network recommendations](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) say: "ChatGPT Voice connects to OpenAI servers over UDP port 3478." and "If UDP access is not allowed, TCP port 443 can be used instead, although UDP is preferred."

A VPN app in system proxy mode usually doesn't carry UDP, so voice either falls back to TCP or fails. System-wide (TUN) mode, with a VPN protocol that carries UDP, gives voice its preferred path. If text chat works and only voice is poor, this is the first thing to check.

## Codex

Codex runs in a terminal, so the terminal rule above applies. OpenAI's network article also says Codex uses WebSocket connections and asks network admins to "allow WebSocket upgrades to chatgpt.com over TCP port 443 for Codex traffic". For you, that means `chatgpt.com` must go through the tunnel from the terminal too, not only `api.openai.com`. If sessions connect and then stall, the same article suggests checking idle-timeout and message-size limits on whatever proxy the traffic passes through.

Codex signs in through your browser with your ChatGPT account, so steps 1 to 5 apply to its sign-in page as well.

## Phone verification and payment

These come from OpenAI's account and payment policies, not from your connection. See [OpenAI's help center](https://help.openai.com/). This guide doesn't cover ways around them.

## How to confirm it's fixed

- `https://chatgpt.com/cdn-cgi/trace` shows a supported `loc=` and the same `ip=` over several reloads.
- A new chat responds, and a small file uploads. OpenAI's network article says uploads need `*.oaiusercontent.com`, so this tests a second domain.
- If you use voice, a short voice exchange works without dropping.
- API, from the terminal you'll use:

  ```sh
  curl https://api.openai.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
  ```

  A list of models means the request got through. A 403 mentioning country or region means the exit is still wrong for this terminal.

## Terms

OpenAI's [supported countries page](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries) says: "Accessing or offering access to our services outside of the countries and territories listed below may result in your account being blocked or suspended." A tunnel doesn't change that. Read it before relying on this guide.

*Last checked: December 2026.*
