# Cookbook — common prompts and the payloads Claude will generate

Each row is a real user prompt followed by the exact JSON body Claude sends
when this skill is loaded. Use these as regression tests or just to learn the
shape of valid inputs.

| # | User prompt                                                       | Claude calls …                  | Key fields                                                                                       |
|---|-------------------------------------------------------------------|---------------------------------|--------------------------------------------------------------------------------------------------|
| 1 | "Take a screenshot of stripe.com"                                 | `take_screenshot`               | `url`, default resolution, `png`                                                                  |
| 2 | "Show me https://example.com on mobile"                           | `take_screenshot`               | `resolution: {375,812}`                                                                          |
| 3 | "Full-page screenshot of https://news.ycombinator.com"            | `take_screenshot`               | `fullSize: true`                                                                                 |
| 4 | "Screenshot https://example.com as a PDF"                         | `take_screenshot`               | `format: "pdf"`                                                                                  |
| 5 | "Capture a PDF of https://example.com full size, no ads"          | `take_screenshot`               | `format: "pdf"`, `fullSize: true`, `blockAds: true`                                              |
| 6 | "Record a 10 s MP4 of https://linear.app scrolling"               | `record_website_video` (sync)   | `format: "mp4"`, `scrollMode: "smooth"`, `smoothScrollSpeed: "normal"`                           |
| 7 | "Make a GIF of https://news.ycombinator.com"                     | `record_website_video` (sync)   | `format: "gif"`, `scrollMode: "step"`                                                            |
| 8 | "Long capture of https://stripe.com, ping me when ready"          | `record_website_video` (async)  | `async: true`, then `check_video_status` every 5 s                                                |
| 9 | "Compare desktop and mobile views of https://example.com"         | two parallel `take_screenshot`s | one `1920x1080`, one `375x812`                                                                   |
| 10| "Screenshot https://example.com at 2x DPR, retina"                | `take_screenshot`               | `resolution: {2880,1800}` (note: API treats width/height as CSS pixels; mention 2× scaling)      |
| 11| "Wait 5 s before snapping https://example.com so the animation settles" | `take_screenshot`        | `delay: 5`                                                                                       |
| 12| "Capture a video of https://example.com but DON'T dismiss cookie banners" | `record_website_video` | `blockCookiesGdpr: false`                                                                        |
| 13| "Take a quick low-res preview of https://example.com"             | `take_screenshot`               | `resolution: {1280,720}`, `format: "jpeg"` (smaller file)                                        |

## Prompt the model yourself

If you want Claude to first *plan* the call before executing, ask:

```text
Before you call the screenshot skill, write out the exact JSON body you
intend to send and explain why you chose each field.
```

This skill will then be called only after you confirm.

## Combining with other tools

This skill works well with:

- **WebFetch / curl** — for fetching the rendered HTML the screenshot came from
- **Image (vision)** — for having Claude look at the resulting PNG and point out
  layout issues
- **Read** — to dump long structured-data pages straight from disk

Example multi-step workflow:

1. `record_website_video` of the user's homepage.
2. `Read` the returned video URL (Claude can fetch via vision-enabled flow).
3. `Edit` the user's CSS based on what was observed.
4. `take_screenshot` again to verify the fix.