# Claude Skill — WebsiteScreenshot.online

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blueviolet.svg)](https://docs.claude.com/en/docs/claude-code/skills)

This repository hosts a [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills)
that lets Claude **take real website screenshots and record videos of any public URL**
by calling the public [WebsiteScreenshot.online](https://websitescreenshot.online) API.

When the skill is installed, Claude automatically discovers it and uses it whenever
a screenshot or video would help answer the user's request — no slash command
required.

---

## What this skill does

| Trigger (examples)                                                                                  | Action                              |
| --------------------------------------------------------------------------------------------------- | ----------------------------------- |
| "Take a screenshot of https://stripe.com"                                                           | Calls `take_screenshot`             |
| "Screenshot the landing page in PDF format at full size"                                            | Calls `take_screenshot` (full+PDF)  |
| "Record a video of https://linear.app scrolling to the bottom"                                      | Calls `record_website_video`        |
| "Capture an animated GIF of https://news.ycombinator.com"                                           | Calls `record_website_video` (gif)  |
| "Show me what https://example.com looks like on mobile"                                             | Calls `take_screenshot` (375×812)   |

The skill returns **public image/video URLs** that Claude can inline into its
reply, so the user sees the result directly in chat.

---

## 1. How to get an API key

The skill calls `https://websitescreenshot.online/api/v1/...`, which requires a
Bearer API key.

1. Go to **<https://websitescreenshot.online>** and sign up (free tier works).
2. Open **Dashboard → API Keys**:
   `https://websitescreenshot.online/<your-locale>/dashboard/api-keys`
   (e.g. `/en/dashboard/api-keys`, `/zh-CN/dashboard/api-keys`).
3. Click **Create new key**, give it a name, copy the token.
   It looks like `ws_<64-hex-chars>` (e.g. `ws_replace_with_your_real_api_key`) and is shown **once**.
4. The free plan includes a small monthly quota. Upgrade from
   <https://websitescreenshot.online/pricing> if you need more.

> The skill never logs the key. It is read from a local env var or passed
> inline by Claude Code.

---

## 2. Installation

### Option A — project-scoped (recommended)

Inside the project where you want Claude to use screenshots:

```bash
mkdir -p .claude/skills
git clone https://github.com/<your-org>/claude-websitescreenshot-skill.git \
  .claude/skills/websitescreenshot-skill
```

Claude Code auto-discovers any `SKILL.md` under `.claude/skills/**/`.

### Option B — user-scoped (all your projects)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/<your-org>/claude-websitescreenshot-skill.git \
  ~/.claude/skills/websitescreenshot-skill
```

### Option C — direct copy

```bash
git clone https://github.com/<your-org>/claude-websitescreenshot-skill.git
# Copy the single SKILL.md file anywhere Claude Code scans
cp claude-websitescreenshot-skill/SKILL.md ~/.claude/skills/websitescreenshot-skill/SKILL.md
```

---

## 3. Configure the API key

The skill reads its credentials from environment variables. Claude Code looks at
the environment of the shell that launched it, so any of these work:

```bash
# One-off, current shell
export SCREENSHOT_API_KEY="ws_replace_with_your_real_api_key"

# Persistent (zsh)
echo 'export SCREENSHOT_API_KEY="ws_…"' >> ~/.zshrc

# Persistent (bash)
echo 'export SCREENSHOT_API_KEY="ws_…"' >> ~/.bashrc

# Per-project (Claude Code reads .env in the project root)
cat >> .env <<'EOF'
SCREENSHOT_API_KEY=ws_replace_with_your_real_api_key
EOF
```

Optional overrides (all have sensible defaults):

| Variable                          | Default                              | Purpose                              |
| --------------------------------- | ------------------------------------ | ------------------------------------ |
| `SCREENSHOT_API_KEY`              | —                                    | **Required.** Bearer token           |
| `SCREENSHOT_API_BASE`             | `https://websitescreenshot.online`   | Override for self-host / staging     |
| `SCREENSHOT_REQUEST_TIMEOUT_MS`   | `60000`                              | Abort a request after N ms           |

If `SCREENSHOT_API_KEY` is missing the skill will tell Claude to ask the user
for it instead of failing silently.

---

## 4. Usage

Just ask Claude in plain English. The skill is auto-invoked when the request
matches its description.

```text
Take a screenshot of https://stripe.com at 1440x900 and show it to me.
```

```text
Record a 10-second MP4 of https://linear.app scrolling smoothly.
```

```text
Screenshot https://news.ycombinator.com as a full-page PDF.
```

```text
Compare the desktop and mobile views of https://example.com — send me two
screenshots, one at 1920x1080 and one at 375x812.
```

Claude will:

1. Detect that a screenshot/video is needed.
2. Build the correct payload (`url`, `resolution`, `format`, etc.).
3. Call the skill, get back a public CDN URL.
4. Inline the image/video into its reply (or attach it as a link).

If the request would exceed your plan quota, Claude surfaces the API's
`USAGE_LIMIT_EXCEEDED` error message directly so the user knows to upgrade.

---

## 5. Tool reference

The skill exposes three pseudo-tools. All return **public 24-hour URLs**.

### `take_screenshot`

```jsonc
{
  "url": "https://example.com",
  "resolution": { "width": 1920, "height": 1080 }, // optional, default 1920×1080
  "fullSize": false,                               // capture the whole page
  "format": "png",                                 // png | jpeg | pdf
  "blockCookiesGdpr": true,
  "blockAds": true,
  "delay": 1                                       // seconds, 0–10
}
```

### `record_website_video`

```jsonc
{
  "url": "https://example.com",
  "resolution": { "width": 1280, "height": 720 },
  "format": "webm",                                // webm | mp4 | gif
  "scrollMode": "smooth",                          // step | smooth
  "smoothScrollSpeed": "normal",                   // slow | normal | fast
  "scrollDistance": 500,                           // 100–1000 px
  "scrollDelay": 1000,                             // 200–5000 ms
  "blockCookiesGdpr": true,
  "blockAds": true,
  "delay": 1,
  "async": false                                   // true → returns requestId
}
```

### `check_video_status`

```jsonc
{ "requestId": "f7c1..." }
```

Returns `{ status: "pending" | "completed" | "error", result?: {...} }`.
Polled by Claude when `async: true` was used.

---

## 6. Common presets Claude uses

| Intent                                  | Suggested call                                           |
| --------------------------------------- | -------------------------------------------------------- |
| Desktop hero shot                       | `resolution: {1920,1080}`, `fullSize: false`, `png`      |
| Mobile shot (iPhone X)                  | `resolution: {375,812}`, `png`                           |
| Full-page PDF for archival              | `fullSize: true`, `format: "pdf"`                        |
| Marketing GIF for Twitter               | `format: "gif"`, `scrollMode: "step"`                    |
| Long-form MP4 walkthrough               | `format: "mp4"`, `scrollMode: "smooth"`, `async: true`   |

Claude picks the closest preset; if you're not happy with the result, just say
"try again at 2x scale" or "make it full page" and it will re-call.

---

## 7. Rate limits & errors

- **10 screenshots / min** and **5 videos / min** per API key.
- `UNAUTHORIZED` → the key is wrong, revoked, or expired. Re-create it from the
  dashboard.
- `USAGE_LIMIT_EXCEEDED` → plan quota used up. Upgrade at
  <https://websitescreenshot.online/pricing>.
- `RATE_LIMITED` → Claude will back off and ask the user to retry in a minute.
- `TIMEOUT` → Claude will retry once with a longer timeout (set
  `SCREENSHOT_REQUEST_TIMEOUT_MS=420000` for very long async videos).

---

## 8. Updating

```bash
cd .claude/skills/websitescreenshot-skill       # or ~/.claude/skills/websitescreenshot-skill
git pull
```

Claude Code picks up changes the next time it loads the skill (no restart
needed for content edits).

---

## 9. Uninstalling

```bash
rm -rf .claude/skills/websitescreenshot-skill
# or, if user-scoped:
rm -rf ~/.claude/skills/websitescreenshot-skill
unset SCREENSHOT_API_KEY
```

---

## 10. License

MIT © Crownbyte LTD — see [LICENSE](LICENSE).

> Website: <https://websitescreenshot.online>
> Issues: open a ticket on this repo
> Support: <support@websitescreenshot.online>