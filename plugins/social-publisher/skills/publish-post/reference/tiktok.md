# TikTok (Direct Post)

Official docs: https://developers.tiktok.com/doc/content-posting-api-reference-direct-post · media transfer: https://developers.tiktok.com/doc/content-posting-api-media-transfer-guide · UX rules: https://developers.tiktok.com/doc/content-sharing-guidelines

Checked against the docs in December 2026.

## Requirements
- A TikTok developer app with Login Kit and the Content Posting API (Direct Post enabled), scope `video.publish`. `setup.md` covers the OAuth flow.
- **Audit.** Until TikTok audits the app, every post is private (`SELF_ONLY`), the posting account itself must be set to private, and at most 5 users can post through it per day. The audit is TikTok's review of the app against its terms; it's meant for apps that serve real creators. Tell the creator this before setup: without the audit, nothing posted through their own app will be public.
- Credentials file keys: `TIKTOK_ACCESS_TOKEN` (expires in 24 hours), `TIKTOK_REFRESH_TOKEN`, `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`.

## Limits
- MP4, WebM or MOV; H.264, H.265, VP8 or VP9; 23 to 60 fps; 360 to 4096 px per side; up to 4 GB.
- Up to 10 minutes, but each creator has their own maximum (`max_video_post_duration_sec` below). Everyone can post 3 minutes.
- Caption (`title`) up to 2,200 characters.
- About 15 posts per creator per day, across all apps. `video/init` allows 6 requests per minute per token.

## What TikTok requires your flow to show
TikTok's guidelines are a condition of the audit. Before the OK, the approval card for TikTok must also include:
- the creator's TikTok nickname, from a fresh `creator_info` call;
- a privacy choice from the options `creator_info` returns, **chosen by the creator, with no default**;
- whether comments, Duet and Stitch are allowed (off unless the creator turns them on; unavailable if the creator disabled them in TikTok);
- whether it's commercial content ("Your brand" or "Branded content"), off by default; branded content can't be private;
- this line: "By posting, you agree to TikTok's Music Usage Confirmation" (and the Branded Content Policy if branded content is on).
Never add a watermark. Tell the creator that processing can take a few minutes.

## Prepare (no post)

1. Creator info (fresh, right before the card):
```
POST https://open.tiktokapis.com/v2/post/publish/creator_info/query/
  Authorization: Bearer <TIKTOK_ACCESS_TOKEN>
  Content-Type: application/json; charset=UTF-8
→ creator_nickname, privacy_level_options, comment_disabled, duet_disabled, stitch_disabled, max_video_post_duration_sec
```
If the response says the creator can't post right now, stop and say so. Check the video length against `max_video_post_duration_sec`.

2. Show the card with TikTok's fields and wait for the OK. On TikTok, the upload and the post are one flow: `video/init` already creates the post. **Nothing from step 3 on runs before the OK.**

## Publish (only after the OK)

3. Init with the file size. Chunks: at least 5 MB and at most 64 MB each; files under 5 MB go in one piece (`chunk_size = video_size`, `total_chunk_count = 1`). `total_chunk_count = floor(video_size / chunk_size)`; the last chunk takes the remaining bytes.
```
POST https://open.tiktokapis.com/v2/post/publish/video/init/
{
  "post_info": {
    "title": "<exact approved caption>",
    "privacy_level": "<the creator's choice>",
    "disable_comment": false, "disable_duet": false, "disable_stitch": false,
    "brand_content_toggle": false, "brand_organic_toggle": false
  },
  "source_info": {
    "source": "FILE_UPLOAD",
    "video_size": <bytes>, "chunk_size": 67108864, "total_chunk_count": <bytes // 67108864>
  }
}
→ data.publish_id, data.upload_url (valid 1 hour)
```
4. Upload the chunks in order: `python3 .social-publisher/tools/split_upload.py tiktok FILE <upload_url> 67108864`. Middle chunks answer 206, the last one 201.
5. Poll every 10 seconds or so:
```
POST https://open.tiktokapis.com/v2/post/publish/status/fetch/
{"publish_id": "<publish_id>"}
```
`PUBLISH_COMPLETE` means posted. `FAILED`: read `fail_reason`.

`PULL_FROM_URL` (TikTok downloads the file itself) only works from a domain or URL prefix verified in the developer portal. For a file on the creator's computer, use `FILE_UPLOAD`.

## Verify
`publicaly_available_post_id` (TikTok's spelling) appears in the status once moderation clears it; the link is `https://www.tiktok.com/@<username>/video/<id>`. A public post also answers 200 at `https://www.tiktok.com/oembed?url=<link>`.

## Tokens
Access tokens last 24 hours. Refresh before each session:
```
POST https://open.tiktokapis.com/v2/oauth/token/
  client_key=...&client_secret=...&grant_type=refresh_token&refresh_token=...
```
Write the new tokens to the credentials file without printing them.
