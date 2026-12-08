# platform-specs

Video and file upload limits for social and messaging platforms, taken only from each platform’s official help pages.

Maintained by [SociHUB](https://socihub.app), a set of browser-based video and image tools. The same data powers the [social media video specs guide](https://socihub.app/en/guides/social-media-video-specs).

## What’s inside
- `data/limits.csv` and `data/limits.json`: one row per rule, 62 rules for 7 platforms: instagram (11), tiktok (8), youtube (9), x (25), whatsapp (6), discord (2), gmail (1).
- Every row has `source_url` (the official page it comes from) and `checked` (the day that page was last opened). 13 official pages, checked between 2026-11-23 and 2026-12-08.
- If a platform’s own page doesn’t state a value, there is no row. Gaps are not filled with estimates.

## Fields
| Field | Meaning |
|---|---|
| `platform` | Platform key: instagram, tiktok, youtube, x, whatsapp, discord, gmail. |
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

## App limits vs API limits
Rows with `scope` = `api` describe a developer API, which often has different limits from the app (X is the clearest case). Rows with `scope` = `guidance` come from a recommendations page, not from an upload limit. Filter by `scope` = `app` and `kind` = `limit` if you only want what the platform enforces in its app.

## How it’s kept current
Each source is re-checked at least every 60 days and whenever a platform announces a change. Changes are listed in `CHANGELOG.md` with the date.

## Found an error?
[Open an issue](https://github.com/socihubapp/platform-specs/issues) with a link to the official page that says otherwise.

## License
CC BY 4.0. Credit “SociHUB platform-specs” with a link to [this repository](https://github.com/socihubapp/platform-specs) or to [socihub.app](https://socihub.app).
