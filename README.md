# platform-specs

Video and file upload limits for social and messaging platforms, taken only from each platform’s official help pages.

Maintained by [SociHUB](https://socihub.app), a set of browser-based video and image tools. The same data powers the [social media video specs guide](https://socihub.app/en/guides/social-media-video-specs).

## What’s inside
- `data/limits.csv` and `data/limits.json`: one row per rule, 82 rules for 10 platforms: instagram (13), tiktok (8), youtube (17), x (25), whatsapp (6), discord (2), linkedin (4), pinterest (3), facebook (3), gmail (1).
- Every row has `source_url` (the official page it comes from) and `checked` (the day that page was last opened). 18 official pages, checked between 2026-11-23 and 2026-12-18.
- If a platform’s own page doesn’t state a value, there is no row. Gaps are not filled with estimates.

## How long can a video be under each limit?
A size limit is really a time limit: once the megabytes are fixed, every extra second takes bits away from every frame. Longest clip that still fits at each resolution (minutes:seconds), 30 fps H.264 with 128 kbps audio:

| Limit (official) | 1080p | 720p | 540p | 480p | 360p |
|---|---|---|---|---|---|
| Discord, free: 20 MB | 0:43 | 1:34 | 2:37 | 3:12 | 5:05 |
| Gmail attachment: 25 MB as published | 0:54 | 1:57 | 3:17 | 4:01 | 6:21 |
| Gmail in practice: about 18.5 MB of file (base64) | 0:40 | 1:27 | 2:25 | 2:58 | 4:42 |
| WhatsApp, slow connection: 64 MB | scaled to 480p by WhatsApp | scaled to 480p by WhatsApp | scaled to 480p by WhatsApp | 10:17 | 16:17 |
| WhatsApp: 100 MB | scaled to 720p by WhatsApp | 7:50 | 13:09 | 16:04 | 25:27 |
| X, free account: 512 MB | 2:20 (duration cap) | 2:20 (duration cap) | 2:20 (duration cap) | 2:20 (duration cap) | 2:20 (duration cap) |

Method: a megabyte is 1,000,000 bytes; 3% is kept for the MP4 container; “fits” means at least 0.055 bits per pixel per frame, a rule of thumb for ordinary footage, not a standard. Seconds = limit in bytes × (1 − container share) × 8 ÷ (width × height × 30 × 0.055 + 128000). It is arithmetic from the published limits in these files; it does not measure what each platform does to a file after upload.

## Fields
| Field | Meaning |
|---|---|
| `platform` | Platform key: instagram, tiktok, youtube, x, whatsapp, discord, linkedin, pinterest, facebook, gmail. |
| `target` | What the rule applies to, e.g. `instagram-reels`, `x`, `x-api`, `youtube-encoding`. |
| `scope` | `app` the app or website · `api` the developer API · `guidance` an official recommendations page. |
| `rule` | Rule name (see the table below). |
| `min` | Lower bound. Sizes and ratios are written as `WxH` (width x height, or left x right of a ratio). |
| `max` | Upper bound, same format as `min`. |
| `allowed` | Allowed or recommended values (codec, chroma, container). JSON: array; CSV: values joined with a vertical bar. |
| `unit` | Unit: px, p, fps, Mbps, MB, GB, s, min, h, kHz. Empty for ratios and value lists. |
| `kind` | `limit` enforced by the platform · `recommend` the platform’s recommendation · `info` informational. |
| `account` | Account type the rule is specific to (`free`, `premium`, `nitro`). Empty means every account. |
| `exclusive` | `true` when the bound itself is not allowed (strictly under or over it). Empty otherwise. |
| `source_url` | The official page the value comes from. |
| `checked` | The day the source page was last opened (YYYY-MM-DD). |

## Rules
| Rule | Meaning |
|---|---|
| `ratio` | Aspect ratio range. |
| `min_side` | Shortest side of the frame. |
| `fps` | Frame rate. |
| `duration` | Video length. |
| `reach_duration` | Length above which the platform says a video is not recommended to new viewers. |
| `video_codec` | Video codec. |
| `chroma` | Chroma subsampling. |
| `scan` | Progressive or interlaced scan. |
| `gop` | Group of pictures structure. |
| `audio_rate` | Audio sample rate. |
| `audio_channels` | Audio channel layout. |
| `record_duration` | Length the in-app camera can record. |
| `container` | File container (MP4, MOV, WebM). |
| `side` | Each side of the frame. |
| `size` | File size. |
| `faststart` | Index (moov atom) at the start of the file. |
| `audio_codec` | Audio codec. |
| `resolution` | Frame size, width x height in pixels. |
| `resolution_portrait` | Frame size for portrait (vertical) video. |
| `bitrate` | Video bitrate. |
| `height` | Frame height (as in 720p, 1080p). |
| `long_video` | Length from which a video counts as long. |
| `height_long` | Frame height for long videos (see `long_video`). |
| `android_duration` | Length when uploading from the Android app. |
| `size_slow` | File size on a slow connection. |
| `height_slow` | Frame height on a slow connection. |
| `status_duration` | Length of a status video. |
| `document_size` | File size when sent as a document. |
| `width` | Image or frame width in pixels. |

## App limits vs API limits
Rows with `scope` = `api` describe a developer API, which often has different limits from the app (X is the clearest case). Rows with `scope` = `guidance` come from a recommendations page, not from an upload limit. Filter by `scope` = `app` and `kind` = `limit` if you only want what the platform enforces in its app.

## How it’s kept current
Each source is re-checked at least every 60 days and whenever a platform announces a change. Changes are listed in `CHANGELOG.md` with the date.

## Found an error?
[Open an issue](https://github.com/socihubapp/platform-specs/issues) with a link to the official page that says otherwise.

## License
CC BY 4.0. Credit “SociHUB platform-specs” with a link to [this repository](https://github.com/socihubapp/platform-specs) or to [socihub.app](https://socihub.app).
