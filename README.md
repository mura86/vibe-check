# ✦ Vibe Check — What's your aura?

A tiny, gorgeous, **fully client-side** web app. Answer 6 playful questions and reveal your **aura**: a one-of-a-kind cosmic card built to be screenshotted and shared.

**[▶ Live demo](#)** · _(GitHub Pages URL goes here once enabled)_

![Vibe Check](og-image.png)

## Why it's different
- **Visually striking.** Animated, living aura orbs (HTML canvas), mesh gradients, and a downloadable share card rendered pixel-perfect at 1080×1350 — made for Instagram, TikTok, and group chats.
- **Built to go viral.** Every result ends in a save/share loop with a "what's yours?" hook and a rarity flex ("only 4% share this aura").
- **Privacy by design / data minimization.** No accounts. No analytics. No servers. No cookies. Nothing is uploaded or stored — your answers live in memory and vanish when you close the tab. The whole thing is one static HTML file.
- **Zero running cost.** Static hosting on GitHub Pages = $0/month. Deterministic results (same name + answers → same aura) with no backend.

## How it works
12 aura archetypes are positioned in a 3-axis personality space — **energy**, **warmth**, and **depth**. Your 6 answers average into a point in that space, a small name-derived hash adds personalization, and you're matched to your nearest aura. Everything (reading, traits, rarity %, frequency) is computed locally.

## Run it
It's a single file — just open `index.html` in any browser. No build step, no dependencies (fonts load from Google Fonts; everything else is inline).

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Wait ~1 minute. Your app is live at `https://<user>.github.io/<repo>/`.
4. Update the `og:image` meta tag and the Live demo link with your Pages URL for rich social previews.

`.nojekyll` is included so Pages serves all files as-is.

## Monetize / support
The app is free. A tasteful **"☕ Tip the creator"** link sits in the footer — edit the `TIP_URL` constant at the top of the `<script>` in `index.html` to your Ko-fi / Buy Me a Coffee / Stripe Payment Link / PayPal.me. Want sponsor or affiliate slots later? They drop cleanly into the result screen.

## Tech
Vanilla HTML/CSS/JS. Canvas for the animated orbs and the exported share image. `navigator.share` for native sharing on mobile with a clipboard fallback on desktop.

## License
MIT — do whatever you want.
