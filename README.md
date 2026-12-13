# TikTok skill

An Agent Skill that helps your AI agent write TikTok videos and photo carousels, check each one against TikTok's limits on your computer, show you a preview, and publish, schedule or queue it through SocialAPI once you say yes. It can also send a post to your TikTok app as a draft.

Not affiliated with, endorsed by, or sponsored by TikTok Pte. Ltd. or its affiliates. TikTok is a trademark of TikTok Pte. Ltd. or its affiliates.

## What it does

| Capability | A request you might type |
| --- | --- |
| Propose hooks for a video, and write a caption, or a title and caption for photos | "Give me 4 hooks and a caption for our croissant video." |
| Check a post against TikTok's limits and fields, on your computer with no network | "Check post.json for TikTok before I send it." |
| Preview the post in a 9:16 frame, with its text and each count against its limit | "Show me a preview of this TikTok post." |
| Explain why a post is refused and offer a version that fits | "Why won't TikTok take this carousel?" |
| Read what your TikTok account allows: who can see a post, the longest video, comments, Duet and Stitch | "Can our TikTok account post a 5-minute video?" |
| Publish now, after you confirm | "Post this video to our TikTok account now." |
| Send a post to your TikTok app as a draft, after you confirm, to add a sound and finish it there | "Put this video in my TikTok drafts." |
| Schedule a post for a time in your timezone | "Schedule this video on TikTok for Friday at 6pm Paris time." |
| Add a post to your Queue, so it takes the next free Slot | "Add this to our TikTok Queue." |
| Save a draft in SocialAPI, which sends nothing to TikTok | "Keep this post for later, don't send it to TikTok yet." |
| Check whether a post went out | "Did yesterday's TikTok post publish?" |

The first four work without a SocialAPI account. The others need one: see [What needs a SocialAPI account](#what-needs-a-socialapi-account).

It does not answer comments, read analytics or edit a published post. TikTok has no text-only post.

## Requirements

- An AI agent that reads Agent Skills (`SKILL.md` files). The agents with install steps below all do.
- Node.js 22 or later, to run the two local scripts. Check with `node --version`.
- Optional: `ffprobe` from FFmpeg on your `PATH`. With it, the check also reads a local video's length. Without it, that check is skipped and the result says so.
- Optional: a SocialAPI account, to upload media, publish, schedule or queue. The Free plan is enough to start.

## Install

The skill lives in this repository, `best-social-media-skills/tiktok-skill`. Each release on the [releases page](https://github.com/best-social-media-skills/tiktok-skill/releases) also has a zip, `tiktok-skill-<version>.zip`, that holds the skill folder.

The Claude Code, Codex, Gemini CLI, Antigravity, Cursor and Copilot CLI plugins also add the SocialAPI MCP server, `https://api.social-api.ai/mcp`. The `skills` CLI, the zip and a manual copy add the skill only: follow [Connect SocialAPI](#connect-socialapi) to give it a way to publish.

### Any agent, with the `skills` CLI

```sh
npx skills add best-social-media-skills/tiktok-skill
```

The `skills` CLI needs Node.js 22.20 or later. It asks which agents to install for. Pass `-a claude-code`, `-a codex`, `-a cursor` (and so on) to choose them yourself, and `-g` to install for your user instead of the current project. `npx skills add best-social-media-skills/tiktok-skill --list` shows what it would install.

### Claude Code

In a Claude Code session:

```text
/plugin marketplace add best-social-media-skills/tiktok-skill
/plugin install tiktok-skill@tiktok-skill
```

From a terminal, the same two steps:

```sh
claude plugin marketplace add best-social-media-skills/tiktok-skill
claude plugin install tiktok-skill@tiktok-skill
```

### Codex

```sh
codex plugin marketplace add best-social-media-skills/tiktok-skill
```

Then start `codex`, type `/plugins`, pick `tiktok-skill` and install it.

### Gemini CLI

```sh
gemini extensions install https://github.com/best-social-media-skills/tiktok-skill
```

### Antigravity

```sh
agy plugin install https://github.com/best-social-media-skills/tiktok-skill
```

### Cursor

```sh
git clone https://github.com/best-social-media-skills/tiktok-skill ~/.cursor/plugins/local/tiktok-skill
```

Then run **Developer: Reload Window** from the Command Palette. To install the skill alone, use `npx skills add best-social-media-skills/tiktok-skill -a cursor`.

### GitHub Copilot

Copilot CLI:

```sh
copilot plugin install best-social-media-skills/tiktok-skill
```

With the GitHub CLI, for Copilot or another agent:

```sh
gh skill install best-social-media-skills/tiktok-skill tiktok-skill
```

VS Code finds the skill in any of the folders listed under [Copy it by hand](#copy-it-by-hand).

### Claude.ai

1. Turn on code execution: **Settings**, then **Capabilities**. On an Enterprise plan an owner may need to allow skills first.
2. Download `tiktok-skill-<version>.zip` from the [releases page](https://github.com/best-social-media-skills/tiktok-skill/releases). Do not unzip it.
3. Open **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)), choose **Add**, then **Upload plugin**, and pick the zip. If your account shows **Customize**, then **Skills** instead, choose **+**, then **Create skill**, then **Upload a skill**.

Claude.ai runs the scripts in its own sandbox. It cannot reach files on your computer, so attach the photos and videos to the conversation.

### Copy it by hand

Copy the folder `skills/tiktok-skill` into a skills folder your agent reads:

| Folder | Read by |
| --- | --- |
| `.agents/skills/` in a project | Codex, Gemini CLI, Antigravity, Cursor, GitHub Copilot, VS Code |
| `.claude/skills/` in a project | Claude Code, Cursor, GitHub Copilot, VS Code |
| `~/.agents/skills/` for your user | Codex, Gemini CLI, Cursor, GitHub Copilot, VS Code |
| `~/.claude/skills/` for your user | Claude Code, Cursor, VS Code |

```sh
git clone https://github.com/best-social-media-skills/tiktok-skill
mkdir -p .agents/skills
cp -r tiktok-skill/skills/tiktok-skill .agents/skills/
```

On Windows PowerShell, the last two lines are:

```powershell
New-Item -ItemType Directory -Force .agents\skills
Copy-Item -Recurse tiktok-skill\skills\tiktok-skill .agents\skills\
```

## Quick start

This first post goes from a draft to published. It needs a SocialAPI account with your TikTok account connected ([Connect SocialAPI](#connect-socialapi)). Steps 1 to 3 work without one.

1. Put the video in your project folder and type:

   > Write the TikTok post for videos/croissants.mp4: how we fold 200 croissants before 5am. Give me a few hooks to choose from.

   The agent writes a post file, such as `croissants-post.json`, with the caption and the video. It asks what it still needs: who can see the post, whether comments, Duet and Stitch are on, whether it promotes your own business or a paying partner, and when it goes out.

2. The agent runs the local check and tells you the result. A caption over 2,200 characters, a photo title over 90, a PNG photo or a photo post without a privacy level is reported, and the agent fixes it and checks again.

3. The agent writes `croissants-post.preview.html` beside the post file and gives you its path. Open it in a browser: you see the video in a 9:16 frame, the caption under it, and each count next to its limit. On a photo post the page shows the title, and the agent gives you the caption in the chat.

4. When the preview looks right, type:

   > Looks good. Post it now.

   The agent uploads the video to SocialAPI, puts the returned media id in the post file, checks it again, and runs SocialAPI's own validation, which also compares the post with what your TikTok account allows. Nothing is published yet.

5. The agent shows you the exact caption, the video, the account, who can see it, comments, Duet and Stitch, the promotion label and "now", and asks one question: send this, yes or no. Type:

   > Yes.

   Any change after this point, even one word of the caption, brings the same question back.

6. The agent publishes the post, then reads its status until it is `published` or `failed`. You get the status and the link to the post on TikTok. The link can come after the status.

To finish the post in the TikTok app instead, ask "Put it in my TikTok drafts": after your yes it arrives in your TikTok inbox, and you post it from there. A video draft carries no caption, so the agent gives you the caption to paste.

To schedule instead, ask "Schedule it for Friday at 6pm Paris time": at step 5 you see the time in your timezone and in UTC. To use your Queue, ask "Add it to our Queue": you see when the next free Slot is.

## What needs a SocialAPI account

| Without an account | With a SocialAPI account |
| --- | --- |
| Writing hooks, captions and titles | Reading what your TikTok account allows |
| Checking the post on your computer (`validate.mjs`) | Uploading local photos and videos, and SocialAPI's own validation of the post |
| The preview page (`preview.mjs`) | Publishing now, scheduling, adding to a Queue, or sending a draft to the TikTok app |
| Advice on TikTok formats and limits | Checking whether a post went out, with its link |

The Free plan includes, from the [plans page](https://docs.social-api.ai/guides/plans):

| Allowance | Free plan |
| --- | --- |
| Brands | 2 |
| Posts per billing period (on the Free plan, a month that starts on the day your SocialAPI account was created) | 10 |
| Interactions (replies and DMs) per billing period | 50 |
| Media storage | 100 MB |

Publishing, scheduling or queueing a post uses one post credit, whatever the number of accounts it goes to. A draft sent to the TikTok app uses one too. A draft saved in SocialAPI and SocialAPI's validation use none. Paid plans have no post limit. Check current prices and allowances on the [plans page](https://docs.social-api.ai/guides/plans).

## Connect SocialAPI

1. Sign up at [app.social-api.ai](https://app.social-api.ai). The Free plan needs no card.
2. Connect your TikTok account in the dashboard. Or, once step 3 is done, ask your agent to "connect my TikTok account to SocialAPI": it gives you a link, you sign in to TikTok and approve, and the account connects.
3. Give your agent a way to reach SocialAPI, in one of two ways:
   - The MCP server. The plugins above add it for you. Otherwise add `https://api.social-api.ai/mcp` (Streamable HTTP) to your agent. In Claude Code:

     ```sh
     claude mcp add socialapi --transport http https://api.social-api.ai/mcp
     ```

     The first time a tool runs, your agent opens a SocialAPI sign-in page. You need no API key. Steps for each agent are in the [MCP server docs](https://docs.social-api.ai/integrations/overview).
   - `socialapi-cli`, when your agent has a shell and Node.js. Sign in once:

     ```sh
     npx -y socialapi-cli login
     ```

     Or create an API key in the dashboard (**API Keys**, then **Create API Key**) and set it as `SOCIALAPI_API_KEY` in your environment:

     ```sh
     export SOCIALAPI_API_KEY="your key"
     ```

     On Windows PowerShell: `setx SOCIALAPI_API_KEY "your key"`, then open a new terminal. The dashboard shows a key once. It starts with `sapi_key_`.

The agent uses the MCP server when it has one, and `socialapi-cli` otherwise. With neither, it gives you these steps and stops before anything leaves your computer.

## Limits

The skill checks a post against these limits before anything is sent. They are SocialAPI's limits for TikTok, plus the rules of each format and field from SocialAPI's [TikTok publishing page](https://docs.social-api.ai/platforms/tiktok/publishing). Limits change, so when this table and SocialAPI's validation disagree, SocialAPI's validation decides.

These rules are not in the table:

- Keep a video at 1 GB or less, the size the publishing page gives.
- A video caption takes at most 30 mentions.
- The longest video depends on your TikTok account.
- A video needs 23 to 60 frames a second and at least 360 pixels on each side. A photo is at most 1080 x 1920 or 1920 x 1080 pixels.
- SocialAPI publishes at most 15 posts in 24 hours, and 25 in an hour, to each TikTok account.

<!-- limits:start -->

| Limit | Value |
| --- | --- |
| Longest text | 2,200 |
| Text length counted in | UTF-16 code units |
| Longest caption on a photo post | 90 |
| Most hashtags | No limit |
| Most mentions | No limit |
| Image types | `image/jpeg`, `image/webp` |
| Largest image | 20 MiB (20,971,520 bytes) |
| Video types | `video/mp4`, `video/quicktime`, `video/webm` |
| Largest video | 4,096 MiB (4,294,967,296 bytes) |
| Shortest video | 3 seconds |
| Carousels | Yes |
| Fewest carousel items | 2 |
| Most carousel items | 35 |
| Videos in a carousel | No |
| Carousel takes images only | No |
| Carousel takes photos only | Yes |
| Scheduled posts | Yes |
| Scheduling mode | `server_side` |
| Other media beside a `platform_attachment_id` | No |
| Media already on the platform (platform_attachment_id) | No |
| Format `inbox-photo` | When `platform_data.post_mode` is `inbox` and `platform_data.media_type` is `photo`, or `platform_data.post_mode` is `inbox` and `platform_data.media_type` is not set and the post has at least 1 image. Media: 1 to 35 images. Crop aspect ratio 0.5625 |
| Format `inbox-video` | When `platform_data.post_mode` is `inbox`. Media: exactly 1 video. Crop aspect ratio 0.5625 |
| Format `photo` | When `platform_data.media_type` is `photo`, or `platform_data.media_type` is not set and the post has at least 1 image. Media: 1 to 35 images. Crop aspect ratio 0.5625 |
| Format `video` | Any other post. Media: exactly 1 video. Crop aspect ratio 0.5625 |
| Field `text` | When the format is `photo` or `inbox-photo`: at most 90 UTF-16 code units. When the format is `inbox-video`: ignored |
| Field `title` | Ignored |
| Field `first_comment` | Ignored |
| Field `platform_data.media_type` | Type string, one of `video`, `photo` |
| Field `platform_data.post_mode` | Type string, one of `direct`, `inbox` |
| Field `platform_data.privacy_level` | Type string, one of `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`, `SELF_ONLY`. When the format is `photo`: required. When `platform_data.brand_content_toggle` is `true`: one of `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`. When the format is `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.description` | Type string, at most 4,000 UTF-16 code units. When the format is `video` or `inbox-video`: ignored |
| Field `platform_data.disable_comment` | Type boolean. When the format is `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.disable_duet` | Type boolean. When the format is `photo` or `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.disable_stitch` | Type boolean. When the format is `photo` or `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.brand_content_toggle` | Type boolean. When the format is `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.brand_organic_toggle` | Type boolean. When the format is `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.is_aigc` | Type boolean. When the format is `photo` or `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.video_cover_timestamp_ms` | Type integer, only when the format is `video`. When the format is `inbox-video` or `inbox-photo`: ignored |
| Field `platform_data.photo_cover_index` | Type integer, only when the format is `photo` or `inbox-photo` |
| Field `platform_data.auto_add_music` | Type boolean, only when the format is `photo`. When the format is `inbox-video` or `inbox-photo`: ignored |

From SocialAPI's `GET /v1/posts/validate`, read on 2026-12-13.

<!-- limits:end -->

## Commands

The agent runs these for you. You can run them yourself from the repository folder; replace `skills/tiktok-skill` with the folder you installed. Both work offline and from any working directory.

### `validate.mjs`

```sh
node skills/tiktok-skill/scripts/validate.mjs <post.json> [--constraints <file>]
```

Checks a post file against `references/constraints.json`, or against the file given with `--constraints`. Try it on an example:

```sh
node skills/tiktok-skill/scripts/validate.mjs examples/posts/invalid/text_too_long.json
```

It prints one JSON document:

```json
{
  "ok": false,
  "platform": "tiktok",
  "issues": [
    {
      "code": "text_too_long",
      "severity": "error",
      "field": "text",
      "message": "Text is 102 UTF-16 units, over the limit of 90 for the format photo.",
      "limit": 90,
      "actual": 102
    }
  ]
}
```

The check covers the text, the media, the time and TikTok's fields in `platform_data`. `title`, `visibility` and `first_comment` draw a warning, because TikTok does not use them. TikTok's own fields may sit on the post under `platform_data.tiktok`, or flat in a target's `platform_data`, whose value wins.

Each issue has a `code`, a `severity` (`error` or `warning`), the `field` it concerns, a `message`, and `limit` and `actual` when a number applies. Warnings never block a post.

| Exit code | Meaning |
| --- | --- |
| 0 | No error. There may be warnings. |
| 1 | At least one error. |
| 2 | Wrong usage, or a file that cannot be read or is not JSON. The message is on stderr. |

### `preview.mjs`

```sh
node skills/tiktok-skill/scripts/preview.mjs <post.json> [--out <file.html>] [--constraints <file>]
```

Writes one self-contained HTML file: the post with its format and its `text`, each photo or video in a 9:16 frame, each count against its limit, and every issue `validate.mjs` finds. The page has a plain layout that does not copy the TikTok app, and it leaves out the `description` of a photo post. Without `--out`, the file goes beside the post file as `<name>.preview.html`. It prints:

```json
{
  "ok": true,
  "file": "/tmp/posts/video.preview.html"
}
```

`file` is the absolute path. `ok` is `false` when the post has an error. The exit codes are the same as `validate.mjs`.

## Examples

`examples/posts/` holds post files in the shape SocialAPI takes. Replace `acc_YOUR_ACCOUNT_ID` with your account id before you send one.

| File | What it shows |
| --- | --- |
| [valid/video.json](examples/posts/valid/video.json) | A public video published now, with Duet and Stitch off, its cover frame and the own-brand label |
| [valid/video-scheduled.json](examples/posts/valid/video-scheduled.json) | A video scheduled with `scheduled_at` and its UTC offset, TikTok's fields set on the target |
| [valid/photo-carousel.json](examples/posts/valid/photo-carousel.json) | Four photos with a title, a caption in `description` and a privacy level, added to the default Queue |
| [valid/in-app-draft-video.json](examples/posts/valid/in-app-draft-video.json) | A video sent to the TikTok app as a draft |
| [valid/in-app-draft-photos.json](examples/posts/valid/in-app-draft-photos.json) | Two photos sent to the TikTok app as a draft, with a title and a caption |

They point to uploaded media by `media_id`: put your own ids there too.

Each file in `examples/posts/invalid/` is refused, and its name is a `code` that `validate.mjs` reports for it: `text_too_long`, `media_count`, `media_kind`, `media_not_found`, `media_type_unsupported`, `carousel_too_many_items`, `carousel_video_not_allowed`, `platform_attachment_id_not_supported`, `field_required`, `field_type`, `field_value_not_allowed`, `field_too_long`, `field_not_allowed`, `queue_conflict`, `scheduled_at_invalid` and `scheduled_at_past`.

## Safety and privacy

- Nothing is published, scheduled, added to a Queue or sent to your TikTok drafts before you approve the exact text, media, account, audience and time. A change after your yes needs a new yes. Checks and drafts saved in SocialAPI need none.
- What leaves your computer at each step:
  - Writing, `validate.mjs` and `preview.mjs`: nothing. The scripts make no network request. When you open the preview, your browser loads any photo or video the post links to by `https` URL.
  - Reading what your account allows: the account id goes to SocialAPI, which asks TikTok.
  - Uploading media: each local file you use goes to SocialAPI.
  - SocialAPI's validation: the post's text, media references and account ids go to SocialAPI. Nothing is published.
  - Publishing, scheduling or queueing: SocialAPI sends the post to TikTok at the time you approved.
  - Checking the status: the post id goes to SocialAPI.
- Your agent sees the files and requests you give it, as with any other task.
- The MCP server signs you in through SocialAPI and needs no key. With `socialapi-cli`, keep the key in `SOCIALAPI_API_KEY` or the CLI's login. Do not put it in a post file, a project file or a commit. The agent never prints or stores a key. If you paste a key into a chat, revoke it in the dashboard and create a new one.
- SocialAPI's privacy policy: [social-api.ai/privacy](https://social-api.ai/privacy).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `node: command not found`, or a syntax error from a script | Install Node.js 22 or later and open a new terminal. |
| Exit code 2 and `cannot read post file` | The path is wrong, or the file is not JSON. A relative path is read from your working directory. |
| Warning `media_local_file` | Normal while drafting. The file must be uploaded before publishing: the agent does it, or asks you for a public `https` link. |
| Warning `video_duration_unchecked` | Install FFmpeg so `ffprobe` is on your `PATH`, or let SocialAPI's validation check the video. |
| Error `text_too_long` with a limit of 90 | On a photo post `text` is the title. Put the caption in `description` under `platform_data.tiktok`. |
| Error `field_required` on `privacy_level` | A photo post must say who can see it, such as `PUBLIC_TO_EVERYONE`. |
| Error `field_value_not_allowed` on `privacy_level` | The level is misspelled, or the post is a paid partnership set to `SELF_ONLY`, which TikTok refuses. |
| Error `media_type_unsupported` | TikTok takes JPEG or WebP photos and MP4, MOV or WebM videos. Convert a PNG first. |
| Error `media_count`, `media_kind` or `carousel_video_not_allowed` | A post takes one video, or 1 to 35 photos, never both. |
| Another error that starts with `field_` | The message names the field and what it may hold. The [limits table](#limits) lists every field. |
| Warning `field_ignored` or `field_unknown` | TikTok does not use that field. Remove it, or correct its name. |
| Warning `format_unknown` | Add photos or videos, and give each uploaded item a `type`, so the check can tell the format. |
| Error `scheduled_at_invalid` or `scheduled_at_past` | Give a future time with its UTC offset, such as `2030-04-02T09:00:00+02:00`. |
| Error `queue_conflict` | Choose one of publish now, a scheduled time, or the Queue. |
| `socialapi-cli` exits with code 2 and `no_credential` | Run `npx -y socialapi-cli login`, or set `SOCIALAPI_API_KEY`. |
| MCP tool calls fail with HTTP 401 | Remove the SocialAPI server from your agent and add it again to sign in again. |
| `validation.privacy_level_unsupported` from SocialAPI | Your account is on the default connection, where every video is public. Use `PUBLIC_TO_EVERYONE` or leave the field out. |
| `validation.invalid_privacy_level` from SocialAPI | Your TikTok account does not offer this level. Ask the agent which ones it does. |
| `429 publishing.velocity_limit` | The TikTok account reached 15 posts in 24 hours or 25 in an hour. Wait, or schedule the post. |
| `429 validation.post_limit_exhausted` | Your plan's posts for this billing period are used up. They all come back when the next period starts. `period_end` in `GET /v1/usage` gives that time, or ask the agent for your usage. |
| The post stays `publishing` | Wait and ask for the status again. Do not post it a second time: it may already be live. SocialAPI settles it at the latest about 2 hours after it started. |
| The post reads `failed` | Ask the agent for the reason in the target's error, and look at your TikTok profile before you send it again. |
| The post reads `published` with no link | A draft sent to the TikTok app has none: open your TikTok inbox. For a published post the link can come later. |
| The agent ignores the skill | Name TikTok in your request. Check that the skill folder is in a folder your agent reads, then start a new session. |

Errors from SocialAPI are listed in the [errors reference](https://docs.social-api.ai/guides/errors).

## Compatibility

- The skill uses the Agent Skills format: one `SKILL.md` with its scripts and references. The agents in [Install](#install) read it.
- The scripts use Node.js built-ins only, with no package to install. Their tests run on Ubuntu and Windows with Node.js 22 on every change. macOS is not in that test run.
- The plugin manifests pass Claude Code's `claude plugin validate --strict`, and the `skills` CLI lists the skill.
- Claude.ai runs the scripts in its own sandbox. It reads attached files only.

## Update and uninstall

| Installed with | Update | Uninstall |
| --- | --- | --- |
| `skills` CLI | `npx skills update tiktok-skill` | `npx skills remove tiktok-skill` |
| Claude Code | `claude plugin update tiktok-skill@tiktok-skill` | `claude plugin uninstall tiktok-skill@tiktok-skill`, then `claude plugin marketplace remove tiktok-skill` |
| Codex | `codex plugin marketplace upgrade tiktok-skill` | Uninstall it in `/plugins`, then `codex plugin marketplace remove tiktok-skill` |
| Gemini CLI | `gemini extensions update tiktok-skill` | `gemini extensions uninstall tiktok-skill` |
| Antigravity | Uninstall, then install again | `agy plugin uninstall tiktok-skill` |
| Cursor | `git -C ~/.cursor/plugins/local/tiktok-skill pull`, then reload the window | Delete `~/.cursor/plugins/local/tiktok-skill` and reload the window |
| Copilot CLI | `copilot plugin update tiktok-skill` | `copilot plugin uninstall tiktok-skill` |
| GitHub CLI | `gh skill update tiktok-skill` | Delete the skill folder it installed |
| Claude.ai | Upload the new zip | Remove it from **Plugins** (or **Skills**) |
| A copy by hand | Copy the new folder over the old one | Delete the folder |

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Support

- A problem with the skill or its scripts: open an issue on [GitHub](https://github.com/best-social-media-skills/tiktok-skill/issues). Include the command, its output and your Node.js version, and never a key.
- A problem with your SocialAPI account, billing or publishing: [social-api.ai/contact](https://social-api.ai/contact). SocialAPI's documentation is at [docs.social-api.ai](https://docs.social-api.ai), and its status at [status.social-api.ai](https://status.social-api.ai).

## License

[MIT](LICENSE), copyright SocialAPI.
