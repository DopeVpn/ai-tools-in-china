# Cursor (now Grok Build)

[Back to the checklist](../README.md) · Official page: [Regions and model availability](https://docs.grok.com/build/agents-window/help/security-and-privacy/regions)

Cursor has been renamed Grok Build. When we checked in December 2026, cursor.com showed "Cursor is now Grok Build", Cursor's documentation had moved to docs.grok.com, and settings were labelled **Grok Build Settings**. This page says "Cursor" because that's what most people still search for. The editor still uses the `cursor.sh` and `cursor.com` hostnames.

The editor itself generally runs from mainland China. The trouble is the models.

## Quick reference

| You see | Most likely cause | Go to |
|---|---|---|
| "This model provider doesn't serve your region", or models missing | Exit unsupported, or the editor not on the tunnel | Fix steps 1 to 4 |
| Replies that never finish behind a proxy | HTTP/2 blocked by the proxy | Step 6 |
| DNS errors after changing or disconnecting the VPN | DNS settings left over from the VPN | Step 4 |
| "suspicious activity" | Request blocked as a security measure | Step 8 |

## What you might see

- **"This model provider doesn't serve your region. Visit https://docs.cursor.com/account/regions for more information."** This is the text quoted at the start of a long-running [Cursor forum thread](https://forum.cursor.com/t/this-model-provider-doesnt-serve-your-region/118453) from July 2025. Newer versions may word it differently.
- **Models missing from the model picker.** The current docs say that when a provider doesn't serve your region, those models are hidden and the rest keep working, so you may see fewer models rather than an error.
- **A "suspicious activity" message.** The [network troubleshooting page](https://docs.grok.com/build/agents-window/help/troubleshooting/network) says: "This message appears when your request is blocked as a security measure. VPNs can sometimes trigger it."
- **Chat or agent replies that never finish loading** when you're behind a proxy.
- **DNS errors after you disconnect or switch the VPN.**
- **cursor.com opens in the browser, but the editor still shows the region error.**

## Why

1. **Model providers' region rules.** The docs say some model providers restrict access by location and that region coverage for Anthropic (Claude) and Google (Gemini) is documented by each provider. They don't say how your region is worked out. User reports consistently tie it to the network your requests come from: the error appears from mainland China and from Hong Kong exits, and goes away through an exit in a supported country.
2. **The editor isn't using the tunnel.** Desktop VPN apps usually set a system proxy. Browsers follow it; the editor, its background processes and its integrated terminal may not.
3. **HTTP/2 through a proxy.** The docs say the editor uses HTTP/2 for streaming and that some proxies block it.
4. **Your own API key doesn't get around it.** The docs note that requests can still fail with your own key if that provider blocks your region.
5. **Leftover DNS settings.** The docs say the editor "can inherit DNS settings from a previously active VPN."

## Fix, in order

1. **Use an exit in a country the model providers support.** Check the lists for the models you want: [OpenAI](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries), [Anthropic](https://www.anthropic.com/supported-countries), [Google AI Studio and Gemini API](https://aistudio.google.com/docs/available-regions). Hong Kong is on none of them. Then hold that exit; turn off automatic server switching.
2. **Put the whole editor on the tunnel.** Switch your VPN app to system-wide (TUN) mode. This covers the editor, its helper processes and its terminal in one go.
3. **If your VPN app routes by domain,** send the editor's hosts through the supported-country exit. The docs' allowlist is `*.cursor.sh`, `*.cursor-cdn.com`, `*.cursorapi.com`, `*.cursorvm.com`, `cursor.com`, `*.cursor.com` and `grok.com`. Sign-in and the AI requests go through `cursor.sh` and `cursor.com`, so those two matter most. A maintained list is [`data/cursor` in v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/blob/master/data/cursor).
4. **Restart properly.** Quit the editor completely and reopen it; reloading the window isn't enough. The docs give this as the fix for DNS settings left over from a VPN, and it also drops connections opened before you switched.
5. **Run the built-in check.** Go to **Grok Build Settings > Network** and click **Run Diagnostic**.
6. **If replies hang behind a proxy,** set **HTTP Compatibility Mode** to **HTTP/1.1** in the same Network settings, then restart. This is the fix the docs give.
7. **If a model is still unavailable,** the docs suggest choosing **Auto**, which picks an available model for each request, or another model that's enabled on your account.
8. **For "suspicious activity",** the docs suggest turning off your VPN first, and if that doesn't help, starting a new chat, waiting a few minutes, or signing in with a different method (Google or GitHub). From mainland China, turning the tunnel off isn't usually an option, so first make sure you're on one steady exit, then try the other steps.

## How to confirm it's fixed

- **Run Diagnostic** passes.
- The models you expect from your plan appear in the model picker.
- A prompt to one of them gets a full streamed reply.
- It still works after you fully quit and reopen the editor.

## Not covered here

Plans, billing and which models your subscription includes are account matters. See the [Grok Build docs](https://docs.grok.com/build/agents-window/help/security-and-privacy/regions) and your account page. This guide doesn't cover ways around provider or account restrictions.

*Last checked: December 2026.*
