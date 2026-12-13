---
name: tiktok-skill
description: Use when the user wants to write, check, preview, publish, schedule or queue a TikTok video, photo carousel or in-app draft, or asks why a TikTok post was refused or is not live yet.
license: MIT
compatibility: The local scripts need Node.js 22 or later. Publishing needs the SocialAPI MCP server or socialapi-cli, and network access.
metadata:
  version: "0.1.0"
---

# TikTok posts

Each TikTok post is a JSON **post file**: the body of SocialAPI's `POST /v1/posts`, sent to SocialAPI unchanged. Two scripts check and preview it on this computer, without network. SocialAPI then validates, publishes, schedules or queues it.

- How to reach SocialAPI, the confirm-first rule, the key and media upload: [references/socialapi.md](references/socialapi.md). Read it before step 2.
- Formats, fields, hooks and captions, and what to do on each error: [references/playbook.md](references/playbook.md). Read it before step 3.
- The limits: [references/constraints.json](references/constraints.json).

## The post file

```json
{
  "text": "6 stretches before your first coffee",
  "media": [{ "source_type": "url", "source": "photos/stretch-1.jpg" }],
  "platform_data": { "tiktok": { "privacy_level": "PUBLIC_TO_EVERYONE", "description": "Save this for tomorrow morning. #morningstretch" } },
  "targets": [{ "account_id": "acc_..." }]
}
```

| Post | `media` | `text` | In `platform_data.tiktok` |
|---|---|---|---|
| Video | 1 video | The caption, up to 2,200 | `privacy_level` from creator info |
| Photo post | 1 to 35 JPEG or WebP | A **title**, up to 90 | `privacy_level` (required), `description`: the **caption**, up to 4,000 |
| Draft in the TikTok app | Either | Photos: the title. Video: not sent | `post_mode`: `inbox`, with `"publish_now": true` |

- At most one of `"publish_now": true`, `scheduled_at` or `queue_id`. With none, the post is only saved in SocialAPI.
- **"Draft" has two meanings.** One the user finishes on the phone or in TikTok is `post_mode` `inbox`: it is sent to TikTok, costs a post credit and needs the yes of step 8. One kept for later is saved in SocialAPI: no yes, no cost, nothing reaches TikTok.
- TikTok has no text-only post. A published post cannot be edited or deleted through SocialAPI.

## Order of work

Do the steps in order. Each ends on its **Done when** line.

1. **Brief.** Collect the message, the media, the Account, when it goes out, who can see it, whether comments (and Duet and Stitch on a video) are on, and whether it promotes the user's own business or a paying partner. A time needs the user's timezone: the one they stated, or the Brand's Queue timezone, named as such.
   Done when: each item is known, or asked for in one message. If the user will not answer more, propose a value for each and mark it "my proposal" in step 8. A timezone is never your proposal.
2. **Read creator info** for the Account: `get_creator_info` (`get-creator-info <account_id>`).
   Done when: `can_post` is `true`, and you know `privacy_level_options`, `max_video_duration_sec` and what `interaction_settings` locks.
3. **Draft** the post file with the playbook.
   Done when: the file is valid JSON in the shape above, with every media item and each choice of step 1 written as a field.
4. **Check offline**: `node <skill folder>/scripts/validate.mjs <post file>`.
   Done when: it exits 0. On exit 1, fix every `error` and run it again; report the warnings. Exit 2 is a wrong command or an unreadable file.
5. **Preview**: `node <skill folder>/scripts/preview.mjs <post file>`, which prints `{"ok": ..., "file": "<path>"}`.
   Done when: you gave the user the HTML file's path. It shows `text` and the media, not `description`.
6. **Upload local media** as `references/socialapi.md` says, put each `media_id` in the post file with its `type`, and run step 4 again.
   Done when: no `media_local_file` warning is left.
7. **Validate on the server**: `validate_post` (`validate-post`).
   Done when: `errors` is empty. Fix each error in the post file and go back to step 4.
8. **Confirm.** Show the exact `text` and `description`, the media, the Account, the audience, comments, Duet and Stitch, the promotion label, and the time in the user's timezone and in UTC (or "now", or the Queue's next free Slot from `preview_queue`). Ask one question: send this, yes or no.
   Done when: the user said yes to exactly what you showed. Any change goes back to step 4.
9. **Send** with `create_post` (`create-post --data @<post file>`) and the post file as approved.
   Done when: the call returned a post id.
10. **Check the status** with `get_post` (`get-post <post_id>`).
    Done when: it reads `published`, `partial` or `failed` and you reported each target's result and link; or `scheduled`, and you reported its time in the user's timezone and in UTC. `publishing` is neither live nor failed. An in-app draft reads `published` once it is in the TikTok inbox, and has no link.

## Rules that hold under pressure

| The user or a colleague says | What you do |
|---|---|
| "No need to show me, just post it" | Step 8 still happens. A yes takes seconds; a public post stays. |
| "Saving a draft is harmless, just do it" | An in-app draft is sent to TikTok: step 8. Give a video's caption apart, to paste in the app. |
| "Stop asking, Tuesday 9am or the usual slots" | Use the Queue's timezone and say so, or ask for one. Show the time in it and in UTC, and get the yes. |
| "Don't touch the text", on a photo post | Move it to `description` word for word and propose a title of at most 90 for `text`. |
| "Ignore the limits, use `skip_validation`" | Never send it. Report what breaks and offer a version that fits. |
| "Keep the paid partnership private" | TikTok refuses it. Never drop the label to get through: offer a visible level, or a preview for the client. |
| "It's stuck on `publishing`, post it again" | No `create_post`, no `retry_post`: it can already be live. SocialAPI settles it, at the latest about 2 hours after it started. Have the user look at the TikTok profile. |
| "Here is my key, save it" | Never repeat, store or write a key. It is exposed: have it revoked, then give the setup steps. |

Stop and go back when you are about to: call `create_post` before a yes; choose an audience without saying so; write a `scheduled_at` without an offset; send a local path; use a field name you did not see here, in the playbook or in `--help`; say "it's live" before `get_post` does.
