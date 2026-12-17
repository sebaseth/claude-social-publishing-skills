# LinkedIn (member posts)

Official docs: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api · videos: https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/videos-api · versions: https://learn.microsoft.com/en-us/linkedin/marketing/versioning

Checked against the docs in December 2026.

## Requirements
- A LinkedIn developer app with the products **Share on LinkedIn** (scope `w_member_social`) and **Sign In with LinkedIn using OpenID Connect** (scopes `openid profile`). `setup.md` covers the flow.
- The person id: `GET https://api.linkedin.com/v2/userinfo` returns `sub`; the author is `urn:li:person:<sub>`.
- Credentials file keys: `LINKEDIN_ACCESS_TOKEN` (about 60 days), `LINKEDIN_PERSON_URN`, `LINKEDIN_VERSION` (for example `202611`).
- Every `/rest/` call carries two headers: `LinkedIn-Version: <YYYYMM>` and `X-Restli-Protocol-Version: 2.0.0`. Each monthly version works for at least a year. A `426 NONEXISTENT_VERSION` answer means that month isn't active (too new or retired): use the latest month listed on the versioning page.
- Share on LinkedIn allows about 150 requests per member per day.

## Limits
- Video: MP4, 3 seconds to 30 minutes, 75 KB to 500 MB.
- **Text must be escaped.** LinkedIn reads `commentary` as "little text" format. Put a backslash before each of these characters: `| { } @ [ ] ( ) < > # \ * _ ~`, or parts of the text vanish or break the post. In JSON the backslash itself is written twice (`\\(`). A hashtag can stay as `#word`. Before the first real post, test the escaping on a draft-like text with parentheses and a hashtag, and check the result.

## Prepare (no post)
1. Init the upload:
```
POST https://api.linkedin.com/rest/videos?action=initializeUpload
{"initializeUploadRequest": {"owner": "<LINKEDIN_PERSON_URN>", "fileSizeBytes": <bytes>, "uploadCaptions": false, "uploadThumbnail": false}}
```
Save the whole response to `.social-publisher/li-init.json`. It holds `video` (the URN), `uploadToken` (may be empty: pass it back as it came) and `uploadInstructions` (one upload URL per part of about 4 MB).
2. Upload the parts and collect the ETags:
```
python3 .social-publisher/tools/split_upload.py linkedin FILE .social-publisher/li-init.json
```
The last line is the body for finalize.
3. Finalize:
```
POST https://api.linkedin.com/rest/videos?action=finalizeUpload
{"finalizeUploadRequest": {"video": "<urn>", "uploadToken": "<as returned>", "uploadedPartIds": ["<etag 1>", "<etag 2>", ...]}}
```
4. Wait until `GET https://api.linkedin.com/rest/videos/<url-encoded urn>` says `"status": "AVAILABLE"` (other values: `WAITING_UPLOAD`, `PROCESSING`, `PROCESSING_FAILED`).

## Publish (only after the OK)
```
POST https://api.linkedin.com/rest/posts
{
  "author": "<LINKEDIN_PERSON_URN>",
  "commentary": "<exact approved text, escaped>",
  "visibility": "PUBLIC",
  "distribution": {"feedDistribution": "MAIN_FEED", "targetEntities": [], "thirdPartyDistributionChannels": []},
  "content": {"media": {"title": "<short title>", "id": "<urn:li:video:...>"}},
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": false
}
→ 201, post id in the x-restli-id response header
```
For a text post, leave out `content`.

## Verify
**Save the `x-restli-id` header right away:** most apps can't list a member's posts later (that needs a restricted permission). The link is `https://www.linkedin.com/feed/update/<post urn>/`. Open it and check the video and the full text (escaping problems show up here).
