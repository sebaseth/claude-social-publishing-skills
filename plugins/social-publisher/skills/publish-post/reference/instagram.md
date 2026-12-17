# Instagram (Reels)

Official docs: https://developers.facebook.com/docs/instagram-platform/content-publishing

Checked against the docs in December 2026. If a call fails with a version or field error, read the current page before changing anything.

## Requirements
- A professional Instagram account (Business or Creator). If it's linked to a Facebook Page that requires Page Publishing Authorization, that has to be done first.
- A Meta app with one of two logins (`setup.md` explains how to choose and set each one up):
  - **Instagram Login** (simplest): host `graph.instagram.com`, permissions `instagram_business_basic` and `instagram_business_content_publish`. The video must be at a public HTTPS URL.
  - **Facebook Login for Business**: host `graph.facebook.com`, permissions `instagram_basic`, `instagram_content_publish` and `pages_read_engagement` (plus `ads_management` and `ads_read` if the person has a Business Manager role on the Page). Lets you upload the file straight from the computer (resumable upload).
- Credentials file keys: `IG_ACCESS_TOKEN`, `IG_USER_ID`, `IG_HOST` (`graph.instagram.com` or `graph.facebook.com`), `IG_API_VERSION` (for example `v27.0`).

## Limits
- MP4 or MOV, moov atom at the front, H.264 or HEVC, 23 to 60 fps, at most 1920 px wide, up to 25 Mbps. AAC audio, 48 kHz max, 128 kbps.
- 3 seconds to 15 minutes. **300 MB max.** 9:16 recommended.
- Caption up to 2,200 characters, 30 hashtags, 20 @mentions.
- 100 posts published through the API per 24 hours (check `GET /{IG_USER_ID}/content_publishing_limit`).
- Music from Instagram's library can't be added through the API: the soundtrack has to be in the file.
- No scheduling parameter.

If the file is over 300 MB, offer a lighter export (same length, lower bitrate) before going on.

## Prepare (no post)

**A. From a public URL** (both logins). The URL must serve the file itself, with no preview or confirmation page. A temporary signed link from the creator's own storage works well; take it down after publishing.

```
POST https://{IG_HOST}/{IG_API_VERSION}/{IG_USER_ID}/media
  media_type=REELS
  video_url=<public https URL of the file>
  caption=<exact approved caption>
  share_to_feed=true
  access_token=<IG_ACCESS_TOKEN>
→ {"id": "<CONTAINER_ID>"}
```

**B. Resumable upload from the computer** (Facebook Login for Business only):

```
POST https://graph.facebook.com/{IG_API_VERSION}/{IG_USER_ID}/media
  media_type=REELS  upload_type=resumable  caption=...  share_to_feed=true
→ {"id": "<CONTAINER_ID>", "uri": "..."}

POST https://rupload.facebook.com/ig-api-upload/{IG_API_VERSION}/<CONTAINER_ID>
  Authorization: OAuth <IG_ACCESS_TOKEN>
  offset: 0
  file_size: <bytes>
  body: the file bytes
```

Then poll the container, once a minute, for up to 5 minutes:

```
GET https://{IG_HOST}/{IG_API_VERSION}/<CONTAINER_ID>?fields=status_code,status&access_token=...
```

`FINISHED` means ready. `ERROR` or `EXPIRED`: read `status`, fix, start a new container. A container that sits unpublished expires within about a day, so prepare close to posting time.

## Publish (only after the OK)

```
POST https://{IG_HOST}/{IG_API_VERSION}/{IG_USER_ID}/media_publish
  creation_id=<CONTAINER_ID>
→ {"id": "<MEDIA_ID>"}
```

## Verify
`GET /<MEDIA_ID>?fields=permalink,media_type,media_product_type,caption`. A reel comes back as `media_type=VIDEO` with `media_product_type=REELS`. Give the creator the `permalink`.
