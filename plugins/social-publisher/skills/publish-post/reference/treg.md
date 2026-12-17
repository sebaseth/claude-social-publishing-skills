# The easy way: treg

[treg](https://treg.to) is a pay-per-use API catalog. Its own apps are already approved by Instagram, TikTok, X and LinkedIn, so the creator only clicks "connect" once per platform: no developer apps, no reviews, no client secrets. treg keeps the tokens on its server; you never hold them. Calls are billed per use to the creator's treg balance (X bills per post).

Use this route unless the creator asks for their own developer apps (`setup.md`).

## Setup (once)

1. Install and sign in, only with the creator's OK:
   ```
   curl -fsSL https://treg.to/install.sh | sh
   treg login
   ```
   `treg login` opens the browser; the creator signs in (GitHub, Google or an emailed code). Never type their password.
2. Connect each platform the creator wants. Each command opens the platform's own consent screen; the creator approves it:
   ```
   treg connections connect --provider instagram
   treg connections connect --provider tiktok
   treg connections connect --provider x
   treg connections connect --provider linkedin
   ```
3. `treg connections ls` shows the connection names. Use those names in the calls below (`<ig>`, `<tt>`, `<x>`, `<li>`).
4. Read-only check, and show the creator which account each one will post as:
   - Instagram: `treg call <ig> /me --query fields=user_id,username` → keep `user_id` as `IG_USER_ID`.
   - TikTok: `treg call <tt> /v2/post/publish/creator_info/query/ --method POST`.
   - X: `treg call <x> /2/users/me` → keep `data.id`.
   - LinkedIn: `treg call <li> /v2/userinfo` → keep `urn:li:person:<sub>` as the author.

## Calling

`treg call <connection> <path>`: the path is a separate argument (joining them gives a 404). Put JSON bodies in a file and pass `--data @file.json`. The body and the path are the platform's own API, so the limits, fields and errors in `instagram.md`, `tiktok.md`, `x.md` and `linkedin.md` all apply. Uploads of file parts go straight to the upload URL the platform returns (`curl -X PUT`), not through treg.

## Instagram (Reel)

Instagram fetches the video from a public URL. Put the final file somewhere with a temporary public link (a cloud folder shared "anyone with the link", a bucket) and use the direct-download URL.
1. Container: `treg call <ig> /<IG_USER_ID>/media --method POST --data @ig.json` with `{"media_type":"REELS","video_url":"<public url>","caption":"…","share_to_feed":true}`.
2. Poll `treg call <ig> /<creation_id> --query fields=status_code,status` until `FINISHED` (about a minute).
3. **After the OK:** `treg call <ig> /<IG_USER_ID>/media_publish --method POST --data '{"creation_id":"<id>"}'`. Get the link with `fields=permalink`.

## TikTok

1. Init: `treg call <tt> /v2/post/publish/video/init/ --method POST --data @tt.json` with `{"post_info":{"title":"<caption>","privacy_level":"PUBLIC_TO_EVERYONE","disable_duet":false,"disable_comment":false,"disable_stitch":false},"source_info":{"source":"FILE_UPLOAD","video_size":<bytes>,"chunk_size":67108864,"total_chunk_count":<bytes // 67108864>}}`. Use a `privacy_level` from `creator_info`.
2. Upload each 64 MB part: `curl -X PUT <upload_url> -H "Content-Type: video/mp4" -H "Content-Range: bytes <a>-<b>/<total>" --data-binary @part` (the last part takes the remainder).
3. Poll `treg call <tt> /v2/post/publish/status/fetch/ --method POST --data '{"publish_id":"<id>"}'` until `PUBLISH_COMPLETE`.

Direct Post publishes as soon as the upload finishes, so on TikTok steps 1 to 3 run **only after the OK**.

## X (post with video)

1. `treg call <x> /2/media/upload/initialize --method POST --data '{"media_type":"video/mp4","total_bytes":<bytes>,"media_category":"tweet_video"}'`.
2. Append 5 MB parts: `treg call <x> /2/media/upload/<id>/append --upload media=@part --upload segment_index=<n>`.
3. `treg call <x> /2/media/upload/<id>/finalize --method POST`, then poll `treg call <x> /2/media/upload -p command=STATUS -p media_id=<id>` until `succeeded`.
4. **After the OK:** `treg call <x> /2/tweets --method POST --data '{"text":"…","media":{"media_ids":["<id>"]}}'`.

If `tweet_video` is refused, try `amplify_video`. Very large files fail: export a lighter version for X.

## LinkedIn (post with video)

Add `-H "LinkedIn-Version: <YYYYMM>" -H "X-Restli-Protocol-Version: 2.0.0"` to every call (a recent month; if it answers 426 `NONEXISTENT_VERSION`, try the previous month).
1. `treg call <li> "/rest/videos?action=initializeUpload" --method POST --data '{"initializeUploadRequest":{"owner":"<person urn>","fileSizeBytes":<bytes>,"uploadCaptions":false,"uploadThumbnail":false}}'`.
2. For each upload instruction, PUT that byte range to its `uploadUrl` and keep the `ETag`.
3. `treg call <li> "/rest/videos?action=finalizeUpload" --method POST --data '{"finalizeUploadRequest":{"video":"<video urn>","uploadToken":"","uploadedPartIds":[<ETags in order>]}}'`, then wait until the video is `AVAILABLE`.
4. **After the OK:** `treg call <li> /rest/posts --method POST --data @li.json` (body and text escaping in `linkedin.md`). The post id comes in the `x-restli-id` header: save it.
