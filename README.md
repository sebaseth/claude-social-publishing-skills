# Claude Social Publishing Skills

**Finish a video, write the caption, say "publish". Claude posts it to Instagram, TikTok, X and LinkedIn through each platform's official API, and only after you approve the exact post.**

This is a [Claude Code](https://claude.com/claude-code) plugin that publishes for you. You hand it a finished video (or a text) and a caption; it checks the file against each platform's limits, uploads the media, shows you one approval card with the final text, the file, the platforms and the time, and posts only when you say so. Then it checks that every post really went out and gives you the links.

I built it to publish my own shorts and use it every week. Its rules come from real posts, including the ones that went wrong.

## How it works

1. **You hand over the post.** A finished video or a text, the caption, and where it goes.
2. **Claude checks the file.** Length, size, aspect ratio and format against each platform's limits, and tells you if a platform needs a lighter version.
3. **Claude prepares everything.** It uploads the media and stops right before the final "publish" call. Nothing is visible to anyone yet.
4. **You approve one card.** The exact text, the file, the platforms and the time. Nothing goes out without your explicit OK for that post, and any change means a new card.
5. **Claude publishes and verifies.** One platform at a time. It checks each post exists, with the video and the full text, before calling it done, and it never reposts blindly when a platform is slow.

## Official APIs, your own accounts

It uses each platform's official API with developer apps you own:

- **Instagram:** Instagram Graph API (Reels), for professional accounts.
- **TikTok:** Content Posting API (Direct Post).
- **X:** X API v2.
- **LinkedIn:** Posts API and Videos API, for member posts.

No third-party posting service sits in the middle, and no password is ever typed for you. The first time, Claude walks you through creating each app and connecting your account. Your keys stay in a local file in your project, out of the chat and out of git.

What you need before the first post (Claude guides you through each step, just say "set up Instagram"):

- **Instagram:** a professional (Business or Creator) account and a Meta developer app.
- **TikTok:** a TikTok developer app with the Content Posting API.
- **X:** an X developer account with paid API access.
- **LinkedIn:** a LinkedIn developer app with "Share on LinkedIn" (it must be linked to a LinkedIn Page).

Each platform has its own rules for new apps: TikTok, for example, keeps posts from unaudited apps private until its review passes. The setup guide tells you what each one needs.

## Posting at a set time

None of these APIs schedule posts. Claude prepares everything ahead, gets your OK on a card that shows the time, and runs only the final step at that hour from a one-time scheduled task. Your computer has to be on.

## Open and readable

It's all text: instructions, the exact API calls for each platform, and two small helpers for uploading large videos in parts, shipped as readable code that Claude writes into your project the first time. You can read every line before anything runs. The helpers never publish: the final call is always a separate step after your OK.

## Install

In Claude Code:

```
/plugin marketplace add sebaseth/claude-social-publishing-skills
/plugin install social-publisher@aldasoro
```

## Pairs with

[Claude Short Video Skills](https://github.com/sebaseth/claude-short-video-skills): record yourself talking to camera and Claude turns the raw take into a finished vertical short. This plugin takes it from there.

## Author

Made by Sebastián Aldasoro. Follow along on X: [@Saldasoro](https://x.com/Saldasoro). Essays at [lab.aldasoro.xyz](https://lab.aldasoro.xyz).

## License

MIT
