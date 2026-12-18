# X (posts with video, text posts)

Official docs: https://docs.x.com/x-api/media/quickstart/media-upload-chunked · https://docs.x.com/x-api/posts/create-post · pricing: https://docs.x.com/x-api/getting-started/pricing

Checked against the docs in December 2026.

## Requirements
- An app in the X developer console with OAuth 2.0 (user context) and scopes `tweet.read tweet.write users.read media offline.access`. `setup.md` covers the flow.
- **It costs money.** The X API is prepaid, pay per use: in December 2026, $0.015 per post and $0.20 per post that contains a link. Media uploads may be billed too. Tell the creator before the first post and check the current pricing page.
- **Posts with a link: use the browser.** At $0.20 per linked post, a post or reply that carries a link is cheaper from X's own composer (free), in a browser where the creator is signed in, with the same approval card and OK.
- **Names with a dot become links.** X turns names like "Character.ai" into a link on its own, and links tend to get less reach. In the main post, write them without the dot ("Character AI") unless the creator wants the link.
- Credentials file keys: `X_CLIENT_ID`, `X_CLIENT_SECRET` (if the app is confidential), `X_ACCESS_TOKEN` (lasts 2 hours), `X_REFRESH_TOKEN`, `X_USER_ID`.

## What the API can't do (since 2026)
- **Quote posts:** removed from self-serve plans on 16 April 2026 (Enterprise only).
- **Replies:** only to posts whose author @mentioned the creator or quoted one of their posts (since 23 February 2026).
For anything else, prepare the text and let the creator post it from the X app or website, where they can also schedule it. If the creator asks you to do it in a browser where they're signed in, follow the same card and OK.

## Limits
- Video (`tweet_video`): up to 20 minutes and 512 MB by default; Premium accounts get longer and larger uploads. A video over the account's limit is refused at posting time (403).
- MP4 with H.264 video and AAC audio is the safe choice.
- Up to 280 characters on free accounts; Premium accounts can post longer text.

## Prepare (no post)
Upload the video and wait until X has processed it:

```
python3 .social-publisher/tools/x_media_upload.py FILE
→ {"media_id": "<MEDIA_ID>", ...}
```

The helper runs the documented steps: `POST /2/media/upload/initialize` (`media_type`, `total_bytes`, `media_category: tweet_video`), `POST /2/media/upload/{id}/append` (multipart `media` + `segment_index`, 4 MB parts), `POST /2/media/upload/{id}/finalize`, then `GET /2/media/upload?command=STATUS&media_id=…` until `succeeded`. Load the credentials file into the environment first, without printing it.

An uploaded media id stays usable for a while (the init response says how long, in `expires_after_secs`), so a video can be uploaded ahead and posted later.

## Publish (only after the OK)

```
POST https://api.x.com/2/tweets
Authorization: Bearer <X_ACCESS_TOKEN>
Content-Type: application/json
{"text": "<exact approved text>", "media": {"media_ids": ["<MEDIA_ID>"]}}
→ {"data": {"id": "<POST_ID>", "text": "..."}}
```

For a text post, leave out `media`. For a thread, post the first one, then each next one with `"reply": {"in_reply_to_tweet_id": "<previous POST_ID>"}` (replying to your own post is allowed).

## Verify
The link is `https://x.com/<username>/status/<POST_ID>`. If the call timed out or the answer was lost, **don't post again**: wait a minute, then check `GET /2/users/<X_USER_ID>/tweets?max_results=5`. A post can show up a little late, and reposting makes a duplicate.

## Tokens
Access tokens last 2 hours. Refresh with:
```
POST https://api.x.com/2/oauth2/token
  grant_type=refresh_token&refresh_token=<X_REFRESH_TOKEN>&client_id=<X_CLIENT_ID>
```
(with HTTP Basic auth of client id and secret for a confidential app). X returns a new refresh token each time: save both, without printing them.
