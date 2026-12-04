# opencode-gemini-agy

Use **Google Antigravity (agy)** OAuth sign-in inside [magpie](https://github.com/yetone/magpie) (or any OpenCode-compatible provider-plugin host) to run **Gemini 4 Neon / Flash Lite** models, with **live 5-hour / weekly quota** on the account card.

Fork of [jenslys/opencode-gemini-auth](https://github.com/jenslys/opencode-gemini-auth), retargeted at Antigravity's `cloudcode-pa` endpoint, plus a per-request proxy, a US-only egress guard, a quota hook and a Qoder-compatible 429 fix.

**[中文说明 →](README.md)**

## Features

- **Antigravity OAuth** — imports `~/.gemini/antigravity-cli/antigravity-oauth-token`, refreshes expired access tokens automatically
- **5 models** (`gemini-agy/<model>`): `gemini-4-neon-xhigh|high|medium` (1M context, 256K output) and `gemini-3.1-flash-lite` / `gemini-3.5-flash-lite` (1M context, 64K output)
- **Live quota** — magpie `auth.usage` hook calls `retrieveUserQuotaSummary`; the account card shows the Gemini 5-hour window, weekly window (and the Claude & GPT bucket) with a Beijing-time reset countdown, e.g. `剩余 23.55% · 3天19小时后刷新（北京 12/8 16:45）`
- **Per-request egress proxy** — every Google request can go through the plugin's own proxy (Bun `fetch({ proxy })`), independent of the system-wide VPN; HTTP/SOCKS or chained proxies work
- **US-only guard** — the real egress country is probed before any Google request; anything but a US exit (including probe failures) is refused
- **429 false-positive fix** — strips the host's security-policy paragraph that Google's content filter mis-flags (on by default; disable with `AGY_KEEP_SECURITY_POLICY=1`)
- **`gquota` command** — query Code Assist quota from a chat

## Install

```bash
magpie plugin add github:futureYYY/opencode-gemini-agy
# or from a local folder
magpie plugin add /path/to/opencode-gemini-agy
```

## Sign in

```bash
magpie plugin login gemini-agy
```

and pick **Import Antigravity sign-in on this computer** (reads `~/.gemini/antigravity-cli/antigravity-oauth-token`; a paid Google AI Pro account is expected), Google OAuth, or an API key.

Set the model, e.g. for Qoder:

```bash
magpie qoder gemini-agy/gemini-4-neon-xhigh
```

## Configuration

Egress proxy — write one proxy URL (HTTP / HTTPS / SOCKS5) to:

```text
~/.config/magpie/gemini-agy-proxy.txt
```

or set `OPENCODE_GEMINI_AUTH_PROXY` (takes precedence).

| Variable | Meaning |
|---|---|
| `OPENCODE_GEMINI_AUTH_PROXY` | egress proxy URL, overrides the proxy file |
| `AGY_TOKEN_FILE` | Antigravity token path (default `~/.gemini/antigravity-cli/antigravity-oauth-token`) |
| `AGY_CLIENT_ID` / `AGY_CLIENT_SECRET` | Antigravity OAuth client (auto-extracted from the local Antigravity install by default) |
| `ANTIGRAVITY_APP_DIR` | Antigravity install dir, when auto-extraction needs help |
| `AGY_DEBUG_LOG` | append debug lines to this file (nothing is written by default) |
| `AGY_KEEP_SECURITY_POLICY` | `1` keeps the system-prompt paragraph that triggers false-positive 429s |
| `OPENCODE_GEMINI_PROJECT_ID` | explicit Google Cloud project id (rarely needed) |

## Quota

```bash
magpie quota refresh gemini-agy
```

```text
gemini-agy · Google AI Pro · you@gmail.com
  Gemini 每周额度    76% (剩余 23.55% · 3天19小时后刷新（北京 12/8 16:45）)
  Gemini 5 小时额度  100% (已耗尽 · 2小时35分后刷新（北京 12/5 00:10）)
  Claude & GPT 每周额度 100% (已耗尽 · 1天12小时后刷新（北京 12/6 10:28）)
```

Gemini models share a weekly and a rolling 5-hour window, consumed proportionally to token cost; the Claude & GPT bucket is separate.

## How it works

The OAuth client is **not shipped in this repo**: it is extracted at runtime from the locally installed Antigravity app (`.../Antigravity/resources/app/out/main.js`), or supplied through `AGY_CLIENT_ID` / `AGY_CLIENT_SECRET`. Requests go to `https://daily-cloudcode-pa.googleapis.com/v1internal:*` (`loadCodeAssist`, `fetchAvailableModels`, `retrieveUserQuotaSummary`, `streamGenerateContent?alt=sse`) with `antigravity/cli/*` User-Agent and `userAgent` / `requestType` / `requestId` body fields. Quota is reported through magpie's `auth.usage(getAuth, provider)` hook (`windows[]` with `resetsAt`, `resetSecs`, `span`, `pool`). The egress guard probes Cloudflare trace / ipinfo (US cached 5 min, non-US 30 s).

## FAQ

- **429 `Individual quota reached`** — a window is used up (usually the 5-hour one); check the quota card and wait for the countdown. Not a ban.
- **429 `Resource has been exhausted` without a quota note** — Google's content filter false-positive on the host's system prompt; this plugin strips that paragraph by default.
- **`Gemini blocked: egress IP is XX, not US`** — proxy down or not a US exit.
- **401 / sign-in expired** — tokens auto-refresh; `invalid_grant` means re-run `magpie plugin login gemini-agy`.
- Provider id is `gemini-agy`, so it never collides with magpie's built-in `google` / `gemini` providers.

## Disclaimer

Unofficial, not affiliated with Google. The OAuth client is extracted from the Antigravity desktop app and intended for automating your own account. Using this plugin may violate the relevant terms of service; rate limits, risk controls or account bans are your own risk.

## License & credits

[MIT](LICENSE) · upstream [jenslys/opencode-gemini-auth](https://github.com/jenslys/opencode-gemini-auth) · [yetone/magpie](https://github.com/yetone/magpie) (`auth.usage` hook contract).
