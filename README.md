# Claude Usage Widget

A tiny always-on-top gauge for Windows showing how much of your Claude usage
limits you have burned through, and when they reset.

*Read this in [Français](README.fr.md).*

<img src="docs/screenshot.png" alt="The widget in the Dark theme" width="366">
<img src="docs/screenshot-ivory.png" alt="The widget in the Ivory theme" width="366">

It sits above the taskbar and never disappears behind it, because the
executable is built with the `uiAccess` privilege — the same one the Magnifier
and the on-screen keyboard use.

## Features

- 5-hour session and 7-day usage, with a countdown to each reset
- Colour shifts from orange to red as you approach the limit
- **Gets out of the way of games**: hides itself while a full-screen app is in
  the foreground, including borderless-fullscreen, and stops re-asserting
  topmost so it cannot kick a game out of its display mode
- Hover for the full breakdown, drag to move, position is remembered
- **Never shows a stale number.** The moment a refresh fails, the gauges give
  way to the reason and what happens next (`API rate limited (429) — auto-retry
  in 37 min`, `Session expired — right-click: Sign in`). A frozen figure looks
  exactly like a fresh one; a plain sentence does not. The border has one
  meaning only: Claude-orange when an update is available
- Adjustable opacity, optional start with Windows
- **English, Français, Español, Deutsch** — right-click → Language
- **Two themes** — right-click → Theme: the original *Dark*, or *Ivory*, built
  on Anthropic's own palette so the widget sits on a light Windows taskbar
  instead of punching a black hole in it
- **Local usage chart** — right-click → *Local usage details*: one stacked bar
  per day of new tokens (cache writes at the bottom, prompts + answers on top)
  over the current and previous month, computed from your local Claude Code
  transcripts. Nothing leaves your machine.
- **Local feed** — the widget reads the limits Claude Code pushes locally on
  every turn instead of polling Anthropic's usage endpoint, which has started
  rate-limiting (HTTP 429). Wired automatically at startup; no network call at
  all while Claude Code is running, and the API poll remains as a fallback,
  now with proper backoff. In return your terminal gains a usage status line.
  See [Where the numbers come from](#where-the-numbers-come-from).
- **Built-in updates** — the widget checks this repository every 6 hours, and
  on every *Refresh* click; when a newer version is published the border turns
  Claude-orange and an *Update available* entry appears at the top of the
  right-click menu
- Claude-styled right-click menu — rounded, orange highlight, painted in
  whichever theme is selected
- Re-asserts topmost only when the taskbar has actually covered it, instead of
  twice a second — no more flicker

<img src="docs/screenshot-usage.png" alt="The local usage chart: one stacked bar per day of new tokens over two months" width="480">

## Requirements (Windows)

- Windows 10 or 11
- .NET Framework 4.x (present on every supported Windows — nothing to install)
- [Claude Code](https://claude.com/claude-code) installed and signed in once

## Install (Windows)

1. [**Download the repository as a ZIP**](https://github.com/Defacedz/claude-usage-widget/archive/refs/heads/main.zip)
   (or *Code → Download ZIP* at the top of this page)
2. Extract it anywhere
3. Double-click **`Installer.bat`** and accept the administrator prompt

Three clicks, nothing to type, and you can read every line before running it —
the sensible habit for any installer, and doubly so for a program that touches
your credentials.

Closed the widget by hand? Double-click **`Launch.bat`** to bring it back — no
reinstall needed. If it is not installed yet, it offers to run the installer.

The window shows `[OK]` and the widget appears in the bottom-left corner.
Right-click it for language, opacity, autostart and quit. Updating later takes
one click: the widget watches this repository, turns its border orange when a
newer version exists, and *Update available* in the right-click menu downloads
and installs it.

<details>
<summary>One-line install (usually blocked by Defender)</summary>

```powershell
irm https://raw.githubusercontent.com/Defacedz/claude-usage-widget/main/web-install.ps1 | iex
```

Recent Microsoft Defender builds refuse to run this: download-and-execute in
one line is the exact command shape of a malware dropper, so it is killed
before it starts (`Trojan:Win32/Commando.A!ml`; PowerShell just reports
*Access denied*). The detection is about the shape of the command, not about
what it downloads — nothing is wrong with your machine. Use the ZIP above
instead.

</details>

### What the installer does

- Builds `ClaudeWidget.cs` **on your machine** with the C# compiler already
  included in Windows. Nothing is downloaded, no build toolchain is needed.
- Creates a self-signed certificate `CN=ClaudeWidget Local` and adds it to the
  machine's trusted root store. Windows only grants `uiAccess` to a signed
  executable installed under `Program Files`, so both steps are mandatory for
  the widget to stay above the taskbar. **Adding a root certificate is not a
  trivial change** — see [Uninstall](#uninstall) to remove it.
- Copies the signed binary to `C:\Program Files\ClaudeWidget\` and starts it.

## Install (macOS)

The macOS version shows the same floating gauge panel as on Windows.
It needs the free Xcode Command Line Tools (`xcode-select --install`) and
Claude Code signed in once. Paste this into **Terminal**:

```sh
curl -fsSL https://raw.githubusercontent.com/Defacedz/claude-usage-widget/main/mac/web-install.sh | sh
```

That downloads this repository to a temporary folder, builds
`mac/ClaudeWidget.swift` **on your machine** and installs the app in
`~/Applications`. At first launch, allow the keychain access ("Always
Allow") — that is where Claude Code keeps the token on macOS. Details,
manual install and uninstall: [`mac/README.md`](mac/README.md).

## Where the numbers come from

Three sources, tried in this order:

1. **The local feed.** Claude Code pushes a JSON blob to its configured
   `statusLine` command on every turn, and that blob carries the same 5-hour
   and 7-day numbers as the usage endpoint — pushed locally, unauthenticated,
   with no rate limit. At startup the widget registers its feed helper
   (`ClaudeWidgetFeed.exe`) as that command in `~/.claude/settings.json`,
   automatically. Two guardrails: a pristine backup is kept as
   `settings.json.widget.bak`, and a statusline configured by another tool is
   never overwritten — that case is the only one where the feed stays off.
   Claude Code renders whatever the command prints, so the widget prints the
   usage summary and your terminal gains a status line. The numbers
   are ignored once the session's last exchange with Claude is more than 10
   minutes old, and a session never overwrites the numbers of a more recent
   one: a terminal left open for days cannot pass off old figures as new. The
   widget then falls back to source 2. Clicking *Refresh* always asks source 2
   first, unless Anthropic is rate-limiting it.

2. **The usage endpoint** (`/api/oauth/usage`), polled at most every 10
   minutes — it carries a daily budget per account, and five-minute polling
   was found sitting right on it. When it answers `429 Too Many Requests`
   the widget waits exactly what the server's `Retry-After` asks (or 3, 10,
   30, then 60 minutes when it says nothing), keeps showing the last known
   numbers at full strength, and recovers on its own. The one-minute retry
   only survives for *network* failures, where it costs nothing remote and
   recovers fast after a wake from sleep.

3. **A one-token message**, only while the usage endpoint is rate-limited.
   Every reply from the Messages API carries the same 5-hour and 7-day numbers
   in its `anthropic-ratelimit-unified-*` headers — that is where Claude Code
   reads them. So during a block, the widget sends Haiku a single `.` and
   reads the headers of the answer: 9 tokens per check, taken from your plan.
   **This is a real request sent with your subscription token from a
   third-party app, which Anthropic may not allow.** It is on by default and
   one click away: right-click → *Fallback while rate-limited*; hovering the
   entry repeats this warning in the widget's language.

## What it reads and writes

This program handles your Claude Code credentials. In full:

| Path | Access | Why |
|---|---|---|
| `%USERPROFILE%\.claude\.credentials.json` | read **and write** | reads the OAuth token to query your usage; writes the refreshed token back (see below) |
| `%APPDATA%\ClaudeWidget\tokens.json` | write | local token cache |
| `%APPDATA%\ClaudeWidget\config.json` | write | position, opacity, language |
| `%APPDATA%\ClaudeWidget\log.txt` | write | diagnostics, capped at 128 KB — **never contains tokens** |
| `%USERPROFILE%\.claude\projects\**\*.jsonl` | read | your local Claude Code transcripts, summed for the local usage chart — read only, nothing is sent anywhere |
| `%USERPROFILE%\.claude\settings.json` | write, at startup | registers the feed helper as the `statusLine` entry, unless another tool already owns it; pristine backup kept as `settings.json.widget.bak` |
| `%APPDATA%\ClaudeWidget\feed.json` | write | the last numbers pushed by Claude Code, parked for the widget — never contains tokens |

**Why it writes back to `.credentials.json`:** the OAuth server rotates refresh
tokens — using one invalidates the previous one. An earlier version kept the
new token to itself, which left Claude Code holding a dead token and forced a
`/login` every few hours. The widget therefore patches `accessToken`,
`refreshToken` and `expiresAt` back into the file, in place, leaving every
other field untouched.

Your tokens are sent to `api.anthropic.com`, `platform.claude.com` and
`console.anthropic.com`, and nowhere else. There is no telemetry.

The usage endpoint (`/api/oauth/usage`) is not a documented public API. It can
change or disappear without notice, and this project is not affiliated with
Anthropic.

## Adding a language

Everything lives in the `I18n` class in `ClaudeWidget.cs`. Copy one of the
`English()` / `French()` blocks, translate the ~25 values, and append it to
`Catalog`:

```csharp
public static readonly Strings[] Catalog = { English(), French(), Spanish(), German(), Italian() };
```

The language menu and the config file are both driven by `Catalog` — there is
nothing else to wire up. Keep `Short5h` / `Short7d` very short, they render in a
24-pixel column. Save the file as **UTF-8 with a BOM**; pull requests welcome.

## Troubleshooting

**The numbers stop updating.** Right-click → *Open log*
(`%APPDATA%\ClaudeWidget\log.txt`) gives the exact reason for the last failure.

**`(429) Too Many Requests` in the tooltip or the log.** Anthropic rate-limits
the undocumented usage endpoint. The widget backs off and recovers on its own —
and while Claude Code is running, the numbers come from the local feed instead,
with no API call to be limited. If you see a 429 with stale gauges, open
Claude Code.

**Microsoft Defender flagged the update (versions up to 2026.09.03).** The
old update button ran `powershell irm ... | iex` — the exact command shape of
a malware dropper, which Defender's ML model rightfully dislikes
(`Trojan:Win32/Commando.A!ml`) and kills mid-flight. Since 2026.09.04 the
widget downloads the repository archive itself and elevates the local
installer instead. To escape an old version stuck behind that detection,
clone this repository and double-click `Installer.bat` — same result, no
download-and-execute pattern involved.

**No status line appears in Claude Code.** Claude Code loads its statusline
when a session starts: only sessions opened *after* the widget wired the feed
show it and push numbers. Sessions already running are unaffected — no need
to close them, the next one you open feeds the widget. If it still does not
appear, another tool probably owns the `statusLine` entry of
`~/.claude/settings.json` — the widget never overwrites a live one (the log
says so at startup); an entry whose target file no longer exists is dead and
gets replaced automatically.

**Nothing refreshes at all, and the log shows timeouts.** The widget requests
IPv4 on purpose: on a router that advertises an IPv6 prefix without actually
routing it, an IPv6 request hangs until the timeout and the gauge freezes. It
switches back automatically if IPv6 is the only working path.

**`Claude Code is not signed in`.** Run Claude Code once so that
`~/.claude/.credentials.json` exists.

**The widget vanished.** A full-screen application is in the foreground; it
comes back on its own. Untick *Hide in full-screen apps* to keep it visible
over full-screen video, at the cost of it reappearing over games.

## Uninstall

1. Right-click the widget → *Quit*
2. Delete `C:\Program Files\ClaudeWidget`
3. Delete `%APPDATA%\ClaudeWidget`
4. Remove the certificate: `certlm.msc` → *Trusted Root Certification
   Authorities* → *Certificates* → delete **ClaudeWidget Local**, then do the
   same under *Trusted Publishers* and *Personal*
5. Remove the `statusLine` entry from `%USERPROFILE%\.claude\settings.json`
   (or restore the backup `settings.json.widget.bak`) — otherwise Claude Code
   keeps trying to run the deleted feed helper

## License

MIT — see [LICENSE](LICENSE).
