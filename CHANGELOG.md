# Changelog

## 0.1.0

First release.

- `validate.mjs` checks a post file against TikTok's limits on your computer, with no network: caption and title length, media type, count and size, the privacy level and the other `platform_data` fields, the time, and, when `ffprobe` is installed, that a local video lasts at least 3 seconds.
- `preview.mjs` writes an HTML page that shows the post in a 9:16 frame with its text and format, each count against its limit, and every problem `validate.mjs` found.
- The skill covers videos, photo carousels and drafts sent to the TikTok app. It reads what the TikTok account allows, checks and previews the post, uploads local media, has SocialAPI validate it and asks you to confirm. Then it publishes, schedules or queues the post and checks its status.
- The playbook gives hooks, caption structure, an example post file for each format, and what to do on each error.
- `examples/posts/` holds 5 valid post files and 16 that the check refuses, each named after its error code.
- Plugin files for Claude Code, Codex, Gemini CLI, Antigravity, Cursor and GitHub Copilot, which also add the SocialAPI MCP server, and a zip of the skill for Claude.ai.
