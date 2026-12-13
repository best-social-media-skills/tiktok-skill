# TikTok playbook: formats, writing, errors

The numbers here are the ones in `references/constraints.json` or on SocialAPI's TikTok page, https://docs.social-api.ai/platforms/tiktok/publishing. Limits change: when they differ, SocialAPI's validation decides.

- [Formats](#formats), with one post file for each
- [Fields](#fields)
- [Creator info and the two kinds of connection](#creator-info-and-the-two-kinds-of-connection)
- [Hook](#hook), [caption](#caption), [photo carousel](#photo-carousel)
- [Labels](#labels)
- [What to show before the yes](#what-to-show-before-the-yes)
- [Errors](#errors)
- [Limits the check does not carry](#limits-the-check-does-not-carry)

## Formats

A post holds one video or only images, never both. Without `media_type`, images make a photo post and anything else is a video.

| Format | Media | Text | Use it for |
|---|---|---|---|
| `video` | 1 MP4, MOV or WebM, 3 seconds or longer, at most 1 GB | `text` is the caption: 2,200 | A demonstration, a story, anything that moves |
| `photo` | 1 to 35 JPEG or WebP, at most 20 MB each | `text` is the title: 90. `description` is the caption: 4,000 | Steps, a list, before and after |
| `inbox-video` | Like `video` | None is sent: the creator writes the caption in the app | A video that still needs a TikTok sound or effect |
| `inbox-photo` | Like `photo` | Like `photo` | Photos the creator wants to finish in the app |

Lengths are counted in UTF-16 units: most emoji count as two.

**Video:**

```json
{
  "text": "How we fold 200 croissants before 5am. #bakery #croissant",
  "media": [{ "source_type": "media_id", "source": "f47ac10b-58cc-4372-a567-0e02b2c3d479", "type": "video" }],
  "platform_data": {
    "tiktok": {
      "privacy_level": "PUBLIC_TO_EVERYONE",
      "disable_comment": false,
      "disable_duet": true,
      "disable_stitch": true,
      "brand_organic_toggle": true,
      "video_cover_timestamp_ms": 2000
    }
  },
  "targets": [{ "account_id": "acc_..." }],
  "publish_now": true
}
```

**Photo post:**

```json
{
  "text": "3 ways to keep sourdough fresh",
  "media": [
    { "source_type": "media_id", "source": "8d5e9b2c-1a3f-4c6d-9e8b-2f7a4c1d6e0b", "type": "image" },
    { "source_type": "media_id", "source": "3b1f7a90-6c2d-4e85-b9a1-0d4f8c3e2a17", "type": "image" }
  ],
  "platform_data": {
    "tiktok": {
      "privacy_level": "PUBLIC_TO_EVERYONE",
      "description": "Sourdough going stale by day two? Number 3 keeps ours soft for five days. #sourdough",
      "disable_comment": false,
      "photo_cover_index": 0
    }
  },
  "targets": [{ "account_id": "acc_..." }],
  "scheduled_at": "2030-04-02T09:00:00+02:00"
}
```

**Draft in the TikTok app:**

```json
{
  "media": [{ "source_type": "media_id", "source": "f47ac10b-58cc-4372-a567-0e02b2c3d479", "type": "video" }],
  "platform_data": { "tiktok": { "post_mode": "inbox" } },
  "targets": [{ "account_id": "acc_..." }],
  "publish_now": true
}
```

TikTok asks the creator for the audience, the interactions and the labels in the app, so a draft takes none of those fields. The creator finishes it from the TikTok inbox. It has no public link. On a creator connection only a video can be sent as a draft.

To keep a caption before its media exist, save the post in SocialAPI with none of `publish_now`, `scheduled_at` and `queue_id`. SocialAPI does not validate a saved draft; `validate.mjs` reports `media_count` until the media are there.

## Fields

These keys go under `platform_data.tiktok`, or flat in a target's `platform_data`, whose value wins. SocialAPI ignores a key it does not know without a warning, so correct every `field_unknown`.

| Key | Formats | What it holds |
|---|---|---|
| `media_type` | All | `video` or `photo`. Only needed when the media do not tell. Write it in lower case |
| `post_mode` | All | `direct` (default) or `inbox`. Write it in lower case |
| `privacy_level` | Video, photo | `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR` or `SELF_ONLY`. See [Creator info](#creator-info-and-the-two-kinds-of-connection) |
| `description` | Photo, photo draft | The caption of a photo post, with its hashtags and mentions |
| `disable_comment` | Video, photo | `true` turns comments off |
| `disable_duet`, `disable_stitch` | Video | `true` turns Duet or Stitch off |
| `brand_organic_toggle` | Video, photo | `true`: the post promotes the creator's own brand |
| `brand_content_toggle` | Video, photo | `true`: a paid partnership. Not with `SELF_ONLY` |
| `is_aigc` | Video | `true` labels the video as AI-generated |
| `video_cover_timestamp_ms` | Video | The cover frame in milliseconds, 0 or more, inside the video |
| `photo_cover_index` | Photo, photo draft | The cover image, counted from 0. Default 0 |
| `auto_add_music` | Photo | `true` adds music TikTok recommends |

`title` and `first_comment` are ignored: the title of a photo post is `text`, and a first comment has to be written after the post is live.

## Creator info and the two kinds of connection

`get_creator_info` gives what TikTok allows this Account right now. Read it for every post.

| It returns | Do |
|---|---|
| `can_post` is `false` | Stop and tell the user: TikTok does not let this Account post publicly (or, on a creator connection, at all) right now |
| `max_video_duration_sec` | Compare it with the video's length. Absent: TikTok gave no value |
| `interaction_settings` | `true` is an interaction the creator turned off in TikTok. A post cannot turn it back on: tell the user |
| `privacy_level_options` | Offer these levels to the user |

An Account is connected in one of two ways, and the rules differ:

| | Default connection | Creator connection |
|---|---|---|
| Video | Always public. `privacy_level` left out or `PUBLIC_TO_EVERYONE`; another value is refused | `privacy_level` required, one of the options |
| Photo post | `privacy_level` required. The options list only `PUBLIC_TO_EVERYONE`, which is always accepted; another level may be accepted: `validate_post` tells | `privacy_level` required, one of the options |
| Interaction left out | Comments, Duet and Stitch are on | Comments, Duet and Stitch are off |

So write a `privacy_level` from the options on every video and photo post: it fits both. Write the `disable_*` fields too, so the result does not depend on the connection. When the options hold only `SELF_ONLY`, every post is private: say so before the user approves.

## Hook

A hook decides whether the rest is seen. TikTok's own advice to advertisers fits any video: open with the hook in the first 6 seconds, state what the viewer gets in the first 3, then the body, then one clear call to action.

Offer 3 to 5 hooks of different types, not one hook in several wordings:

| Type | Example for a bakery |
|---|---|
| Result first | The finished croissant breaking open, then how it was made |
| Open question | "Nobody tells you why your croissants leak butter" |
| Mistake or cost | "We threw away 40 kilos of dough to learn this" |
| Call-out | "If your bread is flat, watch your water" |
| Number | "3 things we check before the oven" |

- Start on the action. No greeting, no logo, no "check out our new...".
- Say the hook aloud and put it on screen in a few words.
- The video must keep the promise of its hook. Never promise reach or "going viral", and never invent a number, a review or a result.
- Film vertically, 9:16, at 720p or more, with sound. Keep words and faces away from the edges, where the app puts its buttons and the caption.

## Caption

For a video this is `text`; for a photo post, `description`.

1. **First line**: the hook again in other words, or the phrase people would search for. People read it first.
2. **Middle**, when it helps: one or two lines of context the video does not give (the place, the date, the price, the steps).
3. **Last line**: one request (save it, come by on Saturday, answer the question). Two requests compete.
4. **Hashtags**: 2 to 5 that name the subject, at the end. Creators report that the TikTok app stops at 5; neither TikTok's developer docs nor SocialAPI's give a limit. Skip fillers such as `#fyp`.

At most 30 mentions in a video caption. Keep the user's words when they say the text is final.

## Photo carousel

- **Title (`text`)**: at most 90, a hook of its own: the result or the number of steps.
- **First image**: the cover, readable small, one idea in large type. `photo_cover_index` picks another one.
- **Then one idea per image**, the strongest first. The next-to-last image sums it up, the last one asks for one thing.
- Same shape for every image, vertical: at most 1080 x 1920 pixels (or 1920 x 1080). JPEG or WebP: convert a PNG first, with the user's agreement when the files were approved.
- **Caption (`description`)**: the search phrase first, then what the images do not say.

## Labels

TikTok requires all three. It may remove or restrict a promotional or paid post that has no label.

| The post | Field | Label TikTok shows |
|---|---|---|
| Promotes the user's own business, products included | `brand_organic_toggle`: `true` | Promotional content |
| Was paid for, or rewarded, by another brand | `brand_content_toggle`: `true` | Paid partnership |
| Is a video with realistic images, sound or people made by AI | `is_aigc`: `true` | Creator labeled as AI-generated |

Ask when the brief does not say. A business Account posting about its own shop is the first row. A photo post has no `is_aigc`: say in the caption that the pictures are AI-generated, or send it as a draft and label it in the app.

## What to show before the yes

TikTok asks apps that post for a creator to let the creator see and choose all of this, so show it in one message:

- The Account's name (`nickname` from creator info).
- The exact `text`, and the exact `description` of a photo post. The preview page shows `text` only.
- The media in order, and the preview file.
- Who can see it. Name the level the user chose; when you chose it, call it your proposal.
- Comments on or off, and Duet and Stitch on a video.
- The label: promotional content, paid partnership, AI-generated, or none.
- The time in the user's timezone and in UTC, or "now".
- The sentence TikTok asks for, which depends on `brand_content_toggle`:
  - `true`, alone or with `brand_organic_toggle`: "By posting, you agree to TikTok's Branded Content Policy and Music Usage Confirmation."
  - Any other post: "By posting, you agree to TikTok's Music Usage Confirmation."
- That a published post cannot be edited and can only be deleted in the TikTok app.

For a draft in the TikTok app: the Account, the media, the title and caption of a photo draft, that it costs a post credit, and the caption of a video to paste in the app.

## Errors

### From `validate.mjs`

| Code | Do |
|---|---|
| `field_required` on `privacy_level` | A photo post needs it. Take it from the user and the options of creator info |
| `text_too_long` at 90 | The text of a photo post is a title. Move the text to `description`, write a title |
| `media_type_unsupported` | JPEG or WebP for photos, MP4, MOV or WebM for a video. Convert, then upload again |
| `media_count`, `media_kind`, `carousel_video_not_allowed` | One video, or 1 to 35 images, never both. `media_type` must fit the files |
| `field_value_not_allowed` on `privacy_level` | A misspelled level, or a paid partnership set to `SELF_ONLY` |
| `field_not_allowed` | A cover or music field of the other format: remove it |
| `field_ignored` (warning) | The format does not use this field: remove it, and tell the user if they asked for it |
| `format_unknown` (warning) | Give each `media_id` item its `type` |

### From SocialAPI, before the post exists

`validate_post` lists these in `errors`; `create_post` returns them.

| Code | Do |
|---|---|
| `validation.privacy_level_required` | Add a level from the options |
| `validation.privacy_level_unsupported` | A video on the default connection is always public: use `PUBLIC_TO_EVERYONE` or leave the field out, and tell the user it will be public |
| `validation.invalid_privacy_level` | The Account does not have this level: offer the options |
| `validation.branded_content_private` | A paid partnership cannot be `SELF_ONLY`: ask for a visible level, keep the label |
| `validation.posting_limit` | TikTok allows this creator connection no level now. Try later |
| `validation.media_count`, `validation.media_required`, `validation.media_type_mismatch`, `validation.unsupported_photo_format` | Fix the media as above |
| `publishing.media.unsupported_source` | TikTok takes `media_id` or `url` items only |
| `publishing.velocity_limit` | 15 posts per 24 hours and 25 per hour for each Account. Wait for `Retry-After`, or schedule: a scheduled post goes out late instead of failing |
| `resource.conflict` | The same text was published on this Account in the last 24 hours. Ask before sending it again |
| `account.reconnection_required` | The user reconnects the TikTok account, then send again |

A warning on `creator_info` means TikTok could not be reached: the photo's privacy level and the video's length were not checked. Validate again before you send.

### On a failed post

Read `error.code` and `error.message` of the target in `get_post`. A retry (`retry_post`) costs a post credit and needs the user's yes.

| Code | Do |
|---|---|
| `platform.tiktok.publish_failed` | TikTok refused the file or could not report the outcome. `message` says why: `frame_rate_check_failed` (23 to 60 frames a second), `picture_size_check_failed` (360 pixels or more on each side of a video; the photo sizes above). Check the TikTok profile, fix the file, then send the corrected post |
| `platform.tiktok.40002` and the other 400 codes | TikTok refused a field or a file. Fix the one `message` names |
| `platform.tiktok.rate_limit` | Wait 5 minutes, then retry. If it repeats, retry after 00:00 UTC |
| `platform.tiktok.auth`, `platform.tiktok.40001`, `40118`, `40125` | The user reconnects the TikTok account |
| `platform.tiktok.unauthorized` | Retry. If it repeats, the user reconnects the account |
| `platform.tiktok.api_error`, `system.internal` | The post can be live all the same: the user looks at the TikTok profile before any retry |

While a target reads `publishing`, do nothing but read it again: the post can already be live. SocialAPI settles it by itself, at the latest about 2 hours after it started. A target can read `published` before its link is there.

## Limits the check does not carry

`validate.mjs` reads the formats and fields above from the `local` object of `constraints.json`. These rules are checked by SocialAPI or by TikTok only:

- A video of at most 1 GB, as SocialAPI's TikTok page says. The limits file holds 4 GB, so `validate.mjs` passes a file between the two.
- The longest video, which depends on the Account.
- The privacy levels this Account has, and a video's level on each kind of connection.
- At most 30 mentions in a video caption.
- The frame rate and the size in pixels.
- At most 6 posts a minute for each Account: TikTok refuses the 7th.
