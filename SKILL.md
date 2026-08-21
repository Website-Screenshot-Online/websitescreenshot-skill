---
name: websitescreenshot-skill
description: Capture full-page or viewport screenshots and scrolling videos of any public URL using the WebsiteScreenshot.online API. Trigger this skill whenever the user asks to take a screenshot of a website, capture a page, record a website video, generate a GIF of a page, or otherwise wants visual output of a URL. Produces a public image/video URL (24 h TTL) that can be inlined in chat. Works with any AI assistant that supports the open Agent Skills spec (Claude Code, Cursor, Cline, OpenAI Codex CLI, Gemini CLI, Roo Code, Zed AI).
metadata:
  author: Crownbyte LTD
  version: 1.0.0
  homepage: https://websitescreenshot.online
  api_base: https://websitescreenshot.online
  requires_env: SCREENSHOT_API_KEY
---

# WebsiteScreenshot.online Skill

This skill lets the AI assistant take real screenshots and scrolling videos of
public websites by calling the
[WebsiteScreenshot.online](https://websitescreenshot.online) REST API. It follows
the open [Agent Skills spec](https://agentskills.io) — a `SKILL.md` with YAML
frontmatter — so it works with any AI tool that implements that spec
(Claude Code, Cursor, Cline, OpenAI Codex CLI, Gemini CLI, Roo Code, Zed AI).
Tools that don't yet support the spec can load this file as a plain instruction
document (see `README.md` for per-tool install instructions).

The skill exposes three commands: **take_screenshot**, **record_website_video**,
and **check_video_status**. All commands return **public URLs** (24 h TTL) that
you can embed in your final reply with `![desc](url)` or as clickable links.

> Website: <https://websitescreenshot.online>
> API key dashboard: <https://websitescreenshot.online/<locale>/dashboard/api-keys>

---

## When to invoke this skill

Invoke this skill whenever the user asks for ANY of the following:

- "Take a screenshot of …"
- "Capture / show me what … looks like"
- "Record a video / scrolling capture of …"
- "Make a GIF of …"
- "Screenshot this URL at full page / at mobile size / as a PDF"
- "Compare the desktop and mobile views of …"
- Implicit: the user shares a URL and the conversation would clearly benefit
  from a visual (e.g. "fix the layout on https://…").

Do NOT invoke for purely textual tasks, internal/private URLs that require
authentication, or URLs the API has already returned in the last few minutes
(unless the user explicitly asks for a refresh).

---

## Setup

The skill needs a Bearer API key in the `SCREENSHOT_API_KEY` env var.

If the variable is missing:

1. Tell the user to sign up at <https://websitescreenshot.online>.
2. Direct them to **Dashboard → API Keys** (`/<locale>/dashboard/api-keys`).
3. Show them how to export it:

   ```bash
   export SCREENSHOT_API_KEY="ws_replace_with_your_real_api_key"
   ```

4. Once set, retry the request.

Optional env vars:

| Variable                        | Default                              | Purpose                                |
| ------------------------------- | ------------------------------------ | -------------------------------------- |
| `SCREENSHOT_API_KEY`            | —                                    | **Required** Bearer token              |
| `SCREENSHOT_API_BASE`           | `https://websitescreenshot.online`   | Override base URL (self-host, staging) |
| `SCREENSHOT_REQUEST_TIMEOUT_MS` | `60000`                              | Abort timeout (ms). Use `420000` for async videos |

---

## API contract

All requests are sent to `${SCREENSHOT_API_BASE}` with header
`Authorization: Bearer ${SCREENSHOT_API_KEY}` and `Content-Type: application/json`.

### `POST /api/v1/screenshot`

Body:

```json
{
  "url": "https://example.com",
  "resolution": { "width": 1920, "height": 1080 },
  "fullSize": false,
  "format": "png",
  "blockCookiesGdpr": true,
  "blockAds": true,
  "delay": 1
}
```

Success response:

```json
{
  "success": true,
  "imageUrl": "https://websitescreenshot.online/screenshots/<id>.png",
  "filename": "<id>.png"
}
```

### `POST /api/v1/video`

Body (additive on top of screenshot fields):

```json
{
  "url": "https://example.com",
  "resolution": { "width": 1280, "height": 720 },
  "format": "webm",
  "scrollMode": "smooth",
  "smoothScrollSpeed": "normal",
  "scrollDistance": 500,
  "scrollDelay": 1000,
  "blockCookiesGdpr": true,
  "blockAds": true,
  "delay": 1,
  "async": false
}
```

Sync success:

```json
{
  "success": true,
  "videoUrl": "https://websitescreenshot.online/screenshots/<id>.webm",
  "filename": "<id>.webm"
}
```

Async success:

```json
{ "success": true, "requestId": "<uuid>" }
```

### `GET /api/v1/video/status?requestId=<uuid>`

```json
{
  "status": "pending",        // or "completed" | "error"
  "siteUrl": "https://…",
  "result": { /* same shape as sync response */ },
  "updatedAt": 1730000000000
}
```

`status: "error"` includes `result.error` and `result.code`.

---

## Implementation steps

When the skill fires, follow these steps:

1. **Confirm `SCREENSHOT_API_KEY`** is set. If not, ask the user to set it
   (see *Setup* above) and stop.
2. **Pick the right command and presets** based on the user's wording:
   - Desktop shot → `take_screenshot`, `resolution: {1920,1080}`, `png`
   - Mobile shot → `resolution: {375,812}`, `png`
   - Full page → `fullSize: true`
   - PDF → `format: "pdf"`
   - Short clip → `record_website_video`, sync, `format: "mp4"`
   - Long page → `record_website_video`, `async: true`, then poll status
3. **Send the request** using `curl` (preferred, no extra deps):

```bash
curl -sS -X POST "$SCREENSHOT_API_BASE/api/v1/screenshot" \
  -H "Authorization: Bearer $SCREENSHOT_API_KEY" \
  -H "Content-Type: application/json" \
  --max-time "${SCREENSHOT_REQUEST_TIMEOUT_MS:-60}" \
  -d '{"url":"https://example.com","resolution":{"width":1920,"height":1080}}'
```

4. **If `async: true`**, poll every 5 s (max 30 attempts) with
   `GET /api/v1/video/status?requestId=<id>` until `status` is `completed` or
   `error`.
5. **Inline the URL** in your reply:

```markdown
![Screenshot of example.com](https://websitescreenshot.online/screenshots/<id>.png)
```

For videos, use a markdown link or `<video controls src="…"></video>`.
6. **Surface API errors verbatim** when `success: false` — the `error` and
   `code` fields are user-readable.

---

## Examples

### Screenshot — desktop viewport

```bash
curl -sS -X POST "$SCREENSHOT_API_BASE/api/v1/screenshot" \
  -H "Authorization: Bearer $SCREENSHOT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url":"https://stripe.com",
    "resolution":{"width":1440,"height":900},
    "format":"png",
    "fullSize":false,
    "blockAds":true,
    "delay":1
  }'
```

### Screenshot — full-page PDF

```bash
curl -sS -X POST "$SCREENSHOT_API_BASE/api/v1/screenshot" \
  -H "Authorization: Bearer $SCREENSHOT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url":"https://news.ycombinator.com",
    "fullSize":true,
    "format":"pdf"
  }'
```

### Video — async MP4

```bash
# 1. Kick off
curl -sS -X POST "$SCREENSHOT_API_BASE/api/v1/video" \
  -H "Authorization: Bearer $SCREENSHOT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url":"https://linear.app",
    "format":"mp4",
    "scrollMode":"smooth",
    "smoothScrollSpeed":"normal",
    "resolution":{"width":1280,"height":720},
    "async":true
  }'
# → {"success":true,"requestId":"f7c1..."}

# 2. Poll
while true; do
  resp=$(curl -sS "$SCREENSHOT_API_BASE/api/v1/video/status?requestId=f7c1..." \
    -H "Authorization: Bearer $SCREENSHOT_API_KEY")
  status=$(echo "$resp" | jq -r .status)
  [ "$status" = "completed" ] && { echo "$resp"; break; }
  [ "$status" = "error" ]     && { echo "$resp" >&2; exit 1; }
  sleep 5
done
```

---

## Troubleshooting

| Symptom                                | Likely cause                            | Fix                                                        |
| -------------------------------------- | --------------------------------------- | ---------------------------------------------------------- |
| `401 UNAUTHORIZED`                     | Key missing / revoked / expired         | Re-create a key at the dashboard                           |
| `429 RATE_LIMITED`                     | > 10 req/min screenshot, > 5 req/min video | Wait 60 s; the skill backs off automatically              |
| `429 USAGE_LIMIT_EXCEEDED`             | Plan quota exhausted                    | Upgrade at <https://websitescreenshot.online/pricing>       |
| `400 INVALID_PARAMETERS`               | Bad `resolution` (e.g. 0) or bad URL    | Re-read the API contract above                             |
| `TIMEOUT` / `504`                      | Job too long for the timeout            | Set `SCREENSHOT_REQUEST_TIMEOUT_MS=420000` for async videos |
| Image link returns `404` after a day   | Normal — results are kept 24 h          | Re-run the skill                                           |

---

## License

MIT © Crownbyte LTD. The skill itself is open source; the underlying service
at <https://websitescreenshot.online> is governed by its own terms of service.