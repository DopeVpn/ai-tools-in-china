# GitHub Copilot

[Back to the checklist](../README.md) · Official pages: [Network settings for GitHub Copilot](https://docs.github.com/en/copilot/concepts/network-settings), [Troubleshooting network errors](https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-network-errors)

GitHub doesn't publish a country list for Copilot the way OpenAI, Anthropic and Google do. Its [supported models page](https://docs.github.com/en/copilot/reference/ai-models/supported-models) says: "The models available to you depend on your Copilot plan and where you're using Copilot, such as GitHub.com or an IDE." It doesn't mention countries (checked December 2026). From mainland China, most Copilot problems come down to reaching GitHub's servers reliably.

## Quick reference

| You see | Most likely cause | Go to |
|---|---|---|
| "could not connect to server" with `ETIMEDOUT` or `ECONNRESET` | Editor can't reach Copilot's endpoints | Fix steps 1 to 3 |
| Certificate errors | Something intercepting TLS | Step 4 |
| Slow or intermittent suggestions | Unreliable direct route to GitHub | Step 2 |
| Fewer models than expected | Plan, policies or admin settings | [How to confirm](#how-to-confirm-its-fixed) |

## What you might see

- **"GitHub Copilot could not connect to server. Extension activation failed: "read ETIMEDOUT" or "read ECONNRESET""** (from GitHub's troubleshooting page)
- **Signing in to GitHub from the editor stalls** or never returns to the editor.
- **Suggestions arrive slowly or stop for a while**, then come back.
- **Certificate errors** such as "unable to verify the first certificate".
- **Fewer models in the chat model picker** than you expected.

## Why

1. **The route to GitHub from mainland China is unreliable.** GitHub is often reachable without a VPN but slow, with interruptions that vary by network and over time.
2. **The editor isn't using the tunnel.** Desktop VPN apps usually set a system proxy that editors and their extensions don't always pick up.
3. **The proxy address starts with `https://`.** GitHub's docs say: "If the proxy URL starts `https://`, the proxy is not currently supported."
4. **Something is intercepting TLS.** VPN apps don't normally do this. Antivirus software and company proxies sometimes do, and that's what certificate errors usually point to.
5. **Model availability.** GitHub ties it to your plan, where you use Copilot, model policies, and whether an organization admin has enabled each model. Some users in mainland China have reported third-party models missing from the picker. GitHub doesn't document a country-based restriction, so we can't confirm the cause.

## Fix, in order

1. **Test the Copilot endpoints from a terminal.** These are GitHub's own diagnostic commands:

   ```sh
   curl --verbose https://copilot-proxy.githubusercontent.com/_ping
   curl --verbose https://api.githubcopilot.com/_ping        # Copilot Chat
   ```

   An HTTP 200 means the endpoint is reachable from that terminal. To test through your VPN app's local proxy:

   ```sh
   curl --verbose -x http://127.0.0.1:<port> -i -L https://copilot-proxy.githubusercontent.com/_ping
   ```

   If the proxied test works and the plain one doesn't, the tunnel is fine and the editor just needs to use it.
2. **Put the editor on the tunnel.** Either switch your VPN app to system-wide (TUN) mode, or set the proxy in the editor:
   - **VS Code:** open Settings, choose **Application**, then **Proxy**, and enter `http://127.0.0.1:<port>`.
   - **JetBrains IDEs:** **Settings > Appearance & Behavior > System Settings > HTTP Proxy**, choose **Manual proxy configuration**, then **HTTP**, and enter the host and port.
   - **Environment variables:** if no proxy is set in the editor, Copilot checks `HTTPS_PROXY`, `https_proxy`, `HTTP_PROXY` and `http_proxy`, in that order. An editor started from the Dock, Start menu or a desktop shortcut may not see variables you set in a terminal. Starting it from that terminal (for example `code .`) avoids that.
   - Use an `http://` address for the proxy, not `https://`.
3. **Restart the editor** so it reconnects through the new path.
4. **Certificate errors:** GitHub's docs suggest, in order, using a proxy that doesn't intercept secure connections or exempting Copilot from it, then installing the custom certificate in your operating system's trust store. Turning off certificate checks is a last resort that GitHub doesn't recommend.
5. **Still failing:** collect Copilot's logs as described from GitHub's [troubleshooting page](https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-network-errors) and check them for the failing hostname.

## Git itself

Copilot's settings don't change how `git` connects. If clones and pushes are slow or fail, either use TUN mode or give git the proxy directly:

```sh
git config --global http.proxy http://127.0.0.1:<port>
git config --global --unset http.proxy      # to remove it again
```

This covers HTTPS remotes. SSH remotes need their own configuration.

## How to confirm it's fixed

- Both `_ping` URLs return HTTP 200 through the path your editor uses.
- Inline suggestions appear as you type.
- Copilot Chat answers a short question.
- The model picker shows the models your plan and organization allow. If some are missing, check the [supported models page](https://docs.github.com/en/copilot/reference/ai-models/supported-models) and your organization's Copilot policies before blaming the network.

*Last checked: December 2026.*
