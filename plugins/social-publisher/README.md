# Social publisher

Publishes a finished video or a post to Instagram (Reels), TikTok, X and LinkedIn through each platform's official API. Connect your accounts the easy way with treg, or with your own developer apps. One approval card per post; nothing goes out without your explicit OK.

The exact API calls live in `skills/publish-post/reference/`, one file per platform. Two small upload helpers ship as readable code in `skills/publish-post/reference/tools.md`; Claude writes them to `.social-publisher/tools/` inside your project folder the first time you use the skill. With your own apps, credentials stay in `.social-publisher/credentials.env`, which is kept out of git.

Install from GitHub:

```
/plugin install social-publisher --marketplace sebaseth/claude-social-publishing-skills
```

Made by Sebastián Aldasoro · X: [@Saldasoro](https://x.com/Saldasoro) · [lab.aldasoro.xyz](https://lab.aldasoro.xyz)
