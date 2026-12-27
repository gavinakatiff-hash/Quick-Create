# Quick Create — Single-Prompt AI Video Ads (BeatAPI · Muse Video 2)

Type a single prompt about your business and generate a postable MP4 social media video ad with realistic people, natural speech, and synchronized audio — powered by **BeatAPI** (`api.beatapi.io`) and Meta's **Muse Video 2** (`muse-video-2`).

## Features
- **One Singular Prompt** — No multi-field forms. Describe your business ad in one sentence, pick aspect ratio (`9:16 Reels/TikTok`, `1:1 Feed`, `16:9 Wide`) and length (`8s`, `10s`, `15s`), and click **Generate Video**.
- **Real People + Synchronized Audio (`muse-video-2`)** — Automatically directs authentic live-action commercials featuring expressive people, natural lighting, spoken dialogue, and ambient sound at 720p MP4.
- **Ready to Post Anywhere** — Instant MP4 download (proxied through `/api/quick-create` so it saves directly as `.mp4`) plus a ready-to-paste social caption and hashtags.
- **Secure Vercel Backend** — Uses `/api/quick-create` (`api/quick-create.mjs`) so `BEATAPI_API_KEY` stays safely on the server, with optional browser-only BeatAPI key entry as a fallback.

## Setup on Vercel
Add your BeatAPI key as an environment variable in your Vercel project:

```bash
vercel env add BEATAPI_API_KEY
```

Once `BEATAPI_API_KEY` is set in Vercel, visitors can generate Muse Video 2 ads immediately with a single prompt and zero setup.
