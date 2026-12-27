# AdForge Studio — Prompt-to-Ad Creative Suite

A lightweight, zero-dependency web app where any business can type a single prompt and immediately generate a complete multi-format ad campaign:

- **Visual Ad Graphics (Downloadable PNGs)** — High-resolution HTML5 Canvas renderer in 4 real ad sizes (`1080×1080` Square, `1080×1920` Story, `1200×628` Landscape Feed, `1200×400` Display Banner), 6 studio templates (*Bold Swiss*, *Editorial*, *Gradient*, *Artisan*, *Split Showcase*, *Neon Drop*), live text & brand palette editing, and custom product photo & logo uploads.
- **Platform-Ready Ad Copy Kit** — Tailored copy with live character counts for Meta (Instagram & Facebook), Google Search Ads, LinkedIn Sponsored Content, X/Twitter, plus audience & starter budget guidance.
- **Short-Form Video Ad & Storyboard** — 15-second and 30-second shot-by-shot scripts for Reels/TikTok/Shorts, plus a live animated 9:16 motion preview player with `.webm` video export.
- **3 A/B Creative Concepts** — Every prompt produces 3 distinct marketing angles (*Direct Offer*, *Problem → Solution*, *Social Proof*) and saves automatically to browser history.
- **Instant Mode + Optional Live AI** — Works immediately with zero API keys via the built-in Smart Ad Engine, or optionally connect **Google Gemini**, **OpenAI** (with DALL-E 3 background art), or **Vercel AI Gateway** in the AI Settings modal.

## Run Locally

No build step or dependencies required. Either:

1. **Open directly in your browser**: double-click `index.html`
2. **Or run a local server**:
   ```bash
   python3 -m http.server 8080
   ```
   Then open `http://localhost:8080` in your browser.

## Deploy to Vercel

Because AdForge Studio is pure static HTML/CSS/JS, you can deploy it directly with:

```bash
vercel
```
