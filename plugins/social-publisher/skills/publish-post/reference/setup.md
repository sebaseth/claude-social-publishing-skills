# Setup: one developer app per platform

Do this once per platform, with the creator. They create the app, accept the platform's terms and submit any review themselves; you explain each screen, prepare the links and store the tokens. Each platform's console changes often: if a screen doesn't match, read the current official page linked below and follow it.

## Ground rules
- **Secrets never go through the chat.** Create `.social-publisher/credentials.env` (and add `.social-publisher/` to `.gitignore` first). Write the non-secret keys yourself (client id, redirect URL). Ask the creator to open the file and paste the client secret themselves.
- Load the file into a command with `set -a; . .social-publisher/credentials.env; set +a`, and never `echo`, `cat` or log it.
- Store tokens with `save_tokens.py` (in `tools.md`), piping the token response straight into it.
- **The redirect URL.** Each app needs one registered redirect URL. You don't need a server: after the creator approves, the browser goes to that URL with `?code=...&state=...` in the address bar. Even if the page doesn't load, the creator copies the `code` value and pastes it in the chat (a code is single-use and expires within minutes, so it's not a lasting secret). Generate a random `state` for each authorization and check it comes back unchanged.
- **PKCE** (X, and TikTok for desktop apps): make a random `code_verifier` (43 to 128 characters), its `code_challenge` = base64url(SHA-256(verifier)) without padding, and keep the verifier in the credentials file until the exchange is done.
- After each platform, run a read-only call and show the creator which account it is.

## Instagram
Docs: https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login

1. The Instagram account must be professional (Business or Creator). In the Instagram app: Settings → Account type and tools.
2. At https://developers.facebook.com/apps, create an app (use case: manage messaging and content on Instagram) and add the **Instagram** product with **Instagram Login**. Add the redirect URL.
3. While the app is in development mode, add the Instagram account under App roles → Instagram testers, and accept the invitation from the Instagram account (Settings → Website permissions or Apps and websites → Tester invites).
4. Authorize: `https://www.instagram.com/oauth/authorize?client_id=<IG_APP_ID>&redirect_uri=<url>&response_type=code&scope=instagram_business_basic,instagram_business_content_publish&state=<state>`
5. Exchange the code (short-lived token):
   `curl -s -X POST https://api.instagram.com/oauth/access_token -F client_id=$IG_APP_ID -F client_secret=$IG_APP_SECRET -F grant_type=authorization_code -F redirect_uri=$IG_REDIRECT_URI -F code=<code>`
   Then the long-lived token (about 60 days):
   `curl -s "https://graph.instagram.com/access_token?grant_type=ig_exchange_token&client_secret=$IG_APP_SECRET&access_token=<short token>" | python3 .social-publisher/tools/save_tokens.py .social-publisher/credentials.env IG_ACCESS_TOKEN=access_token`
   (Chain the two calls in one script so the short token is never printed.)
6. Account check: `GET https://graph.instagram.com/<version>/me?fields=user_id,username` → save `user_id` as `IG_USER_ID`; show the username.
7. Refresh before 60 days: `GET https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=<token>`.

To upload files straight from the computer (no public URL), Instagram needs Facebook Login for Business instead, with the account linked to a Facebook Page. Offer it only if the creator has no way to make a temporary public link.

## TikTok
Docs: https://developers.tiktok.com/doc/login-kit-web · https://developers.tiktok.com/doc/content-posting-api-get-started

1. At https://developers.tiktok.com, create an app. Add **Login Kit** and **Content Posting API**, and turn on **Direct Post**. Add the redirect URL (TikTok requires https). Scopes: `user.info.basic`, `video.publish`.
2. Before the audit, posts are private only and the TikTok account must be set to private while posting (`tiktok.md`, "Requirements"). The creator decides whether to apply for the audit; it's done in the developer portal.
3. Authorize: `https://www.tiktok.com/v2/auth/authorize/?client_key=<key>&scope=user.info.basic,video.publish&response_type=code&redirect_uri=<url>&state=<state>` (add `code_challenge` and `code_challenge_method=S256` for a desktop app).
4. Exchange:
   `curl -s -X POST https://open.tiktokapis.com/v2/oauth/token/ -H "Content-Type: application/x-www-form-urlencoded" -d "client_key=$TIKTOK_CLIENT_KEY&client_secret=$TIKTOK_CLIENT_SECRET&code=<code>&grant_type=authorization_code&redirect_uri=$TIKTOK_REDIRECT_URI" | python3 .social-publisher/tools/save_tokens.py .social-publisher/credentials.env TIKTOK_ACCESS_TOKEN=access_token TIKTOK_REFRESH_TOKEN=refresh_token`
   (URL-encode the code; it may contain `*` and `!`.)
5. Account check: `creator_info/query` (`tiktok.md`) and show the nickname.

## X
Docs: https://docs.x.com/fundamentals/authentication/oauth-2-0/authorization-code

1. At https://console.x.com (developer console), create an app, turn on **OAuth 2.0**, type Web App or Native App, permissions Read and write, and add the redirect URL. Add prepaid credits if the creator agrees to the cost (`x.md`, "Requirements").
2. Authorize: `https://x.com/i/oauth2/authorize?response_type=code&client_id=<id>&redirect_uri=<url>&scope=tweet.read%20tweet.write%20users.read%20media%20offline.access&state=<state>&code_challenge=<challenge>&code_challenge_method=S256`
3. Exchange (add `-u "$X_CLIENT_ID:$X_CLIENT_SECRET"` for a confidential app):
   `curl -s -X POST https://api.x.com/2/oauth2/token -H "Content-Type: application/x-www-form-urlencoded" -d "grant_type=authorization_code&code=<code>&redirect_uri=$X_REDIRECT_URI&code_verifier=$X_CODE_VERIFIER&client_id=$X_CLIENT_ID" | python3 .social-publisher/tools/save_tokens.py .social-publisher/credentials.env X_ACCESS_TOKEN=access_token X_REFRESH_TOKEN=refresh_token`
4. Account check: `GET https://api.x.com/2/users/me` → save `data.id` as `X_USER_ID`; show the username.

## LinkedIn
Docs: https://learn.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow

1. At https://www.linkedin.com/developers/apps, create an app (it must be linked to a LinkedIn Page; the creator's own page works). Under Products, add **Share on LinkedIn** and **Sign In with LinkedIn using OpenID Connect**. Under Auth, add the redirect URL.
2. Authorize: `https://www.linkedin.com/oauth/v2/authorization?response_type=code&client_id=<id>&redirect_uri=<url>&scope=openid%20profile%20w_member_social&state=<state>`
3. Exchange:
   `curl -s -X POST https://www.linkedin.com/oauth/v2/accessToken -H "Content-Type: application/x-www-form-urlencoded" -d "grant_type=authorization_code&code=<code>&redirect_uri=$LINKEDIN_REDIRECT_URI&client_id=$LINKEDIN_CLIENT_ID&client_secret=$LINKEDIN_CLIENT_SECRET" | python3 .social-publisher/tools/save_tokens.py .social-publisher/credentials.env LINKEDIN_ACCESS_TOKEN=access_token`
4. Account check: `GET https://api.linkedin.com/v2/userinfo` → save `urn:li:person:<sub>` as `LINKEDIN_PERSON_URN`; show the name.
5. The token lasts about 60 days. When it expires, run the authorization again.
