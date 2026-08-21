# WebsiteScreenshot.online Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blueviolet.svg)](https://agentskills.io)
[![MCP](https://img.shields.io/badge/MCP-server%20available-purple.svg)](https://github.com/Website-Screenshot-Online/mcp-screenshot-server)

A model-agnostic **Skill** that lets any modern AI assistant **take real
website screenshots and record scrolling videos of any public URL** by calling
the [WebsiteScreenshot.online](https://websitescreenshot.online) REST API.

When installed, the assistant automatically discovers the skill and uses it
whenever a screenshot or video would help answer the user's request — no slash
command required.

| Trigger                                                                                    | Action                              |
| ----------------------------------------------------------------------------------------- | ----------------------------------- |
| "Take a screenshot of https://stripe.com"                                                 | `take_screenshot`                   |
| "Screenshot the landing page in PDF format at full size"                                  | `take_screenshot` (full+PDF)        |
| "Record a video of https://linear.app scrolling to the bottom"                            | `record_website_video`              |
| "Capture an animated GIF of https://news.ycombinator.com"                                 | `record_website_video` (gif)        |
| "Show me what https://example.com looks like on mobile"                                   | `take_screenshot` (375×812)         |

The skill returns **public image/video URLs** that the assistant can inline
into its reply so the user sees the result directly in chat.

---

## Which AI tools does this work with?

The Skill follows the open [Agent Skills spec](https://agentskills.io) — a
SKILL.md with YAML frontmatter (`name`, `description`). Most modern AI coding
tools already implement it; the rest fall back to `AGENTS.md` or our **MCP
server** (universal compatibility).

### ✅ Drop-in (no work — just clone into the right dir)

| Tool                       | Install path                                  | Notes |
| -------------------------- | --------------------------------------------- | ----- |
| **Claude Code**            | `~/.claude/skills/websitescreenshot-skill/`   | First-class skill support |
| **Cursor**                 | `~/.cursor/skills/websitescreenshot-skill/`   | Also reads `.agents/skills/`, `.claude/skills/`, `.codex/skills/` |
| **Cline** (VS Code)        | `~/.cline/skills/websitescreenshot-skill/`    | Enable in Settings → Features → Skills |
| **OpenAI Codex CLI**       | `~/.agents/skills/websitescreenshot-skill/`   | Standard Agent Skills spec |
| **Gemini CLI**             | `~/.gemini/skills/websitescreenshot-skill/`   | Experimental flag must be enabled (see below) |
| **Roo Code**               | `~/.roo/skills/websitescreenshot-skill/`      | Or `~/.agents/skills/` |
| **Zed AI** (since v1.4.0)  | `~/.agents/skills/websitescreenshot-skill/`   | Also reads AGENTS.md |

### ⚙️ One-time setup, then drop-in

| Tool                  | Setup                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------- |
| **Gemini CLI**        | Enable the experimental flag in `~/.gemini/settings.json`:<br>`"experimental": { "skills": true }` |

### 🪛 Wrapper required (copy the SKILL.md body into another file)

| Tool                       | Wrap into                                                                                |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| **Continue.dev**           | `.continuerules` with `name`/`version`/`description`/`always: false` frontmatter         |
| **GitHub Copilot**         | `AGENTS.md` or `.github/copilot-instructions.md` (loses progressive disclosure)         |
| **ChatGPT / Codex web**    | Zip + upload through claude.ai → Settings → Features (code execution required)          |
| **Windsurf**               | `AGENTS.md` (always-on) or `.windsurf/rules/websitescreenshot.md` (scoped)              |
| **JetBrains Junie**        | `.junie/guidelines.md` or `AGENTS.md`                                                    |

### 🌐 Universal fallback — MCP server

For any tool that supports [Model Context Protocol](https://modelcontextprotocol.io/)
(Claude Desktop, Claude Code, Cursor, Cline, Continue, Zed, Windsurf, Gemini
CLI, Codex CLI, …) you can also use the
[**`mcp-screenshot-server`**](https://github.com/Website-Screenshot-Online/mcp-screenshot-server)
which exposes the same three operations (`take_screenshot`,
`record_website_video`, `check_video_status`) as MCP tools. See that repo for
host-specific config snippets.

---

## 1. Get an API key

The skill calls `https://websitescreenshot.online/api/v1/...`, which requires a
Bearer API key.

1. Sign up at <https://websitescreenshot.online> (free tier works).
2. Open **Dashboard → API Keys**:
   `https://websitescreenshot.online/<your-locale>/dashboard/api-keys`
   (e.g. `/en/dashboard/api-keys`, `/zh-CN/dashboard/api-keys`).
3. Click **Create new key**, give it a name, copy the token.
   It looks like `ws_<64-hex-chars>` and is shown **once**.
4. The free plan includes a small monthly quota. Upgrade at
   <https://websitescreenshot.online/pricing> if you need more.

> The skill never logs the key. It is read from a local env var.

---

## 2. Install

Pick the install command for your AI tool. Project-scoped keeps the skill
confined to one repo; user-scoped makes it available everywhere.

### Claude Code / Cursor / Cline / Roo / Zed / Codex CLI / Gemini CLI

```bash
# User-scoped (recommended — works across all your projects)
git clone https://github.com/Website-Screenshot-Online/websitescreenshot-skill.git \
  ~/.claude/skills/websitescreenshot-skill      # ← Claude Code

# → For Cursor:        ~/.cursor/skills/websitescreenshot-skill
# → For Cline:         ~/.cline/skills/websitescreenshot-skill
# → For Codex CLI:     ~/.agents/skills/websitescreenshot-skill
# → For Gemini CLI:    ~/.gemini/skills/websitescreenshot-skill
# → For Roo Code:      ~/.roo/skills/websitescreenshot-skill
# → For Zed AI:        ~/.agents/skills/websitescreenshot-skill

# Project-scoped (committable so your team shares it)
mkdir -p .claude/skills   # or .cursor/skills, .cline/skills, .agents/skills …
git clone https://github.com/Website-Screenshot-Online/websitescreenshot-skill.git \
  .claude/skills/websitescreenshot-skill
```

### Windsurf

```bash
# Easiest: drop the SKILL.md body into a scoped rule
mkdir -p .windsurf/rules
cp ~/.claude/skills/websitescreenshot-skill/SKILL.md .windsurf/rules/websitescreenshot.md
```

### GitHub Copilot

```bash
# Append to your repo-level AGENTS.md (Copilot picks it up automatically)
cat ~/.claude/skills/websitescreenshot-skill/SKILL.md >> AGENTS.md
# …or put the whole body in .github/copilot-instructions.md for repo-wide application
```

### Continue.dev

Create `.continuerules` at your repo root:

```yaml
---
name: websitescreenshot-skill
version: 1.0.0
description: Capture screenshots and videos of any public URL via the WebsiteScreenshot.online API.
always: false
---

# Paste the body of SKILL.md here (everything after the frontmatter).
```

### JetBrains Junie

```bash
cp ~/.claude/skills/websitescreenshot-skill/SKILL.md .junie/guidelines.md
# Junie reads .junie/guidelines.md by default; otherwise set the path in Settings.
```

### MCP server (any tool that supports MCP)

See the dedicated repo: <https://github.com/Website-Screenshot-Online/mcp-screenshot-server>
— gives you the same three operations as MCP tools with no SKILL.md needed.

---

## 3. Configure the API key

The skill reads its credentials from the environment of the AI process. The
exact mechanism depends on the host:

```bash
# One-off, current shell
export SCREENSHOT_API_KEY="ws_<your-key>"

# Persistent (zsh)
echo 'export SCREENSHOT_API_KEY="ws_…"' >> ~/.zshrc

# Persistent (bash)
echo 'export SCREENSHOT_API_KEY="ws_…"' >> ~/.bashrc

# Per-project (Claude Code, Codex CLI, Gemini CLI all auto-read .env)
cat >> .env <<'EOF'
SCREENSHOT_API_KEY=ws_<your-key>
EOF
```

Optional overrides:

| Variable                          | Default                              | Purpose                              |
| --------------------------------- | ------------------------------------ | ------------------------------------ |
| `SCREENSHOT_API_KEY`              | —                                    | **Required.** Bearer token           |
| `SCREENSHOT_API_BASE`             | `https://websitescreenshot.online`   | Override for self-host / staging     |
| `SCREENSHOT_REQUEST_TIMEOUT_MS`   | `60000`                              | Abort timeout (ms). Use `420000` for async videos |

If the key is missing, the assistant will tell the user to set it rather than
failing silently.

---

## 4. Usage

Just ask your AI assistant in plain English. The skill is auto-invoked when
the request matches its description.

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

The assistant will:

1. Detect that a screenshot/video is needed.
2. Build the correct payload (`url`, `resolution`, `format`, …).
3. Call the skill, get back a public CDN URL.
4. Inline the image/video into its reply.

If the request would exceed your plan quota, the assistant surfaces the API's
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
Polled by the assistant when `async: true` was used.

---

## 6. Common presets

| Intent                                  | Suggested call                                           |
| --------------------------------------- | -------------------------------------------------------- |
| Desktop hero shot                       | `resolution: {1920,1080}`, `fullSize: false`, `png`      |
| Mobile shot (iPhone X)                  | `resolution: {375,812}`, `png`                           |
| Full-page PDF for archival              | `fullSize: true`, `format: "pdf"`                        |
| Marketing GIF for Twitter               | `format: "gif"`, `scrollMode: "step"`                    |
| Long-form MP4 walkthrough               | `format: "mp4"`, `scrollMode: "smooth"`, `async: true`   |

---

## 7. Rate limits & errors

- **10 screenshots / min** and **5 videos / min** per API key.
- `UNAUTHORIZED` → key wrong/revoked/expired. Re-create it from the dashboard.
- `USAGE_LIMIT_EXCEEDED` → plan quota used up. Upgrade at
  <https://websitescreenshot.online/pricing>.
- `RATE_LIMITED` → back off and retry in ~1 minute.
- `TIMEOUT` → retry once with `SCREENSHOT_REQUEST_TIMEOUT_MS=420000`.

---

## 8. Updating

```bash
cd ~/.claude/skills/websitescreenshot-skill   # or wherever you cloned it
git pull
```

Most AI hosts pick up changes the next time they load the skill (no restart
needed for content edits).

---

## 9. Uninstalling

```bash
# User-scoped
rm -rf ~/.claude/skills/websitescreenshot-skill   # (or the corresponding path for your tool)

# Project-scoped
rm -rf .claude/skills/websitescreenshot-skill
unset SCREENSHOT_API_KEY
```

---

## 10. License

MIT © Crownbyte LTD — see [LICENSE](LICENSE).

> Website: <https://websitescreenshot.online>
> Issues: open a ticket on this repo
> Support: <support@websitescreenshot.online>