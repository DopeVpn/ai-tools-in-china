# Gemini, Google AI Studio, the Gemini API and NotebookLM

[Back to the checklist](../README.md)

Two separate things stand in the way. Google is blocked in mainland China, so everything from Google, sign-in included, needs the tunnel. Then each Gemini product checks where you are against its own list, and the lists differ:

- [Where you can use the Gemini web app](https://support.google.com/gemini/answer/13575153)
- [Gemini mobile app availability](https://support.google.com/gemini/answer/14579026)
- [Available regions for Google AI Studio and Gemini API](https://aistudio.google.com/docs/available-regions)

When we checked in December 2026, the AI Studio and Gemini API list did not include mainland China, Hong Kong or Macau. The web app list did include Hong Kong and Macau, and listed "Mainland China (Workspace only)". So the same exit can work for one Gemini product and not another. Lists change; check the one for the product you use.

## Quick reference

| You see | Most likely cause | Go to |
|---|---|---|
| "Gemini isn't currently supported in your country" | Exit not on the web app's list, IPv6, or the account's region | Fix steps 1 to 6 |
| API `FAILED_PRECONDITION`, "User location is not supported" | Exit not on the API list, or Google places it elsewhere | Steps 1, 2 and 7 |
| AI Studio sends you to the available-regions page | Exit not on the AI Studio list | Steps 1 and 2 |
| Works signed out, fails signed in | Account's region | Step 6 |
| Browser sign-in finishes, CLI can't connect | Terminal not on the tunnel | Step 8 |

## What you might see

- **Gemini web app:** "Gemini isn't currently supported in your country. Stay tuned!" (as quoted on [Google's AI developer forum](https://discuss.ai.google.dev/t/gemini-web-ui-blocks-my-account-with-isnt-currently-supported-in-your-country-but-all-account-region-data-shows-us-japan-and-it-works-when-signed-out/188745), October 2026)
- **Gemini API:** HTTP `400` with status `FAILED_PRECONDITION` and the message "User location is not supported for the API use." (widely reported on the same forum, for example [this thread](https://discuss.ai.google.dev/t/gemini-api-blocks-tokyo-linode-ip-as-unsupported-location/180214))
- **AI Studio:** you land on Google's available-regions page, which opens with "If you reached this page while trying to open Google AI Studio, your region may not be supported."
- **Google sign-in** doesn't load, or Google asks you to confirm it's you from a new location.
- **Command-line tools:** the browser part of sign-in finishes, then the tool can't connect.

## Why

1. **Google isn't reachable without the tunnel.** If any Google request goes out directly, from the browser, the app or a terminal, it fails.
2. **The exit isn't on that product's list.** A Hong Kong exit is the common case for AI Studio and the API.
3. **Google can place your address differently from lookup sites.** Google appears to use its own location data. In the API thread linked above, a developer's Tokyo cloud server got the location error while public lookup sites placed it in Tokyo; about two months later the same address worked. We don't know of a public page that shows where Google places your address.
4. **The account has a region too.** Google's [Privacy & Terms FAQ](https://policies.google.com/faq) says: "When you create a new account, we associate your account with a region based on where you created your Google Account." It also says: "If you move to a new region, it can take about a year for the region you're associated with to update." In the web app report quoted above, Gemini loaded when signed out and refused when signed in, on the same connection.
5. **Some Gemini hosts take a different route.** The Gemini apps talk to more hosts than `gemini.google.com`. A domain rule that only covers the visible address leaves backend requests on another path, which can be an exit Gemini doesn't accept.
6. **IPv6.** Google serves its sites over IPv6 as well as IPv4. If IPv6 leaves the device outside the tunnel, or the exit's IPv6 address is placed in a different country from its IPv4 one, Gemini sees a different location from the one you checked.
7. **Terminal tools aren't using the tunnel.**

## Fix, in order

1. **Pick the right list.** Work out which product is failing (web app, mobile app, AI Studio, API, NotebookLM) and check its list.
2. **Check your exit.** Open [ipinfo.io](https://ipinfo.io/) in the same browser. Google has no equivalent of the `/cdn-cgi/trace` page that ChatGPT and Claude have, so this is the closest check. Reload a few times to confirm the address stays the same.
3. **Keep Google AI hosts on one route.** If your VPN app routes by domain, use a maintained list rather than writing your own: [`data/google-deepmind` in v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind) covers Gemini, AI Studio, the Gemini API (`generativelanguage.googleapis.com`), backend hosts such as `geminiweb-pa.clients6.google.com` and `robinfrontend-pa.googleapis.com`, NotebookLM and Code Assist. Sending all Google traffic through the same exit is simpler still.
4. **Rule out IPv6.** Run the IPv6 test in [network-checks.md](network-checks.md#4-ipv6). If IPv6 is in play, turn it off on the device and try again.
5. **Start a clean session.** Reconnect, then open a private window and sign in again. A tab opened before the tunnel was up can keep showing the old message.
6. **Separate network from account.** Open Gemini signed out, then signed in, on the same connection. If only signed-in fails, the network is probably fine and the account's region is the likelier cause. Google's [Privacy & Terms FAQ](https://policies.google.com/faq) explains how to ask for a review if that region is wrong.
7. **If one exit is refused and another in a supported country works,** that's Google's placement of the first address. Use the one that works and stay on it.
8. **Terminal tools:** switch your VPN app to system-wide (TUN) mode, or set `HTTPS_PROXY` before starting the tool ([how](network-checks.md#6-apps-editors-and-terminals)). Google doesn't document proxy-variable support for its command-line tools in one place, and user reports vary by version, so if the variable doesn't help, use TUN mode. Note that, according to the [Gemini CLI docs](https://geminicli.com/docs/reference/configuration/), "Gemini CLI was replaced by Antigravity CLI on June 18th, 2026" for unpaid-tier and Google One users. The network advice is the same for both.

## How to confirm it's fixed

- gemini.google.com, signed in, answers a new prompt.
- aistudio.google.com opens without sending you to the available-regions page.
- API: run the curl example from Google's [Gemini API getting-started guide](https://ai.google.dev/gemini-api/docs/generate-content/get-started) in the terminal you'll use. A normal reply means the request got through. `FAILED_PRECONDITION` with "User location is not supported" means the exit is still wrong for that terminal.
- The address at ipinfo.io stays the same through a working session.

## Not covered here

Account eligibility (age, Workspace or school accounts), sign-in verification and billing are Google account policies. See [Gemini Apps Help](https://support.google.com/gemini/). This guide doesn't cover ways around them.

*Last checked: December 2026.*
