# 404 // VANTA CITY — "The Last Transmission"

A custom 404 page. Normal pages on your site are untouched; only missing URLs land here.

## Install (important)
- Upload **only `404.html`** as your host's 404 page. Do NOT upload it as `index.html` — that would replace your real homepage.
- The host must answer missing URLs with this file **and HTTP status 404** (GitHub Pages, Netlify, Cloudflare Pages, Vercel, nginx `error_page 404 /404.html;` all do this).
- Test: open `https://yoursite/this-does-not-exist`, in a fresh tab.

## What was fixed
- Removed the `/three.min.js` first-try load. On a 404 route the host answers that path with this HTML page, which threw a fatal error. Now loads Three.js r128 from cdnjs → jsDelivr → unpkg with timeouts, and ignores stray resource errors.
- Added the brief's gates: human-language explanation, always-visible HOME and BACK (works in a fresh tab with zero history), visible SOUND mute (key M) + VOICE toggle (key V), `prefers-reduced-motion` path (no shake, flicker, roll, FOV drift, grain), `<noscript>` fallback.
- Fixed duplicate `id="grain"`, and a voice-lock bug that could leave the game silent if voices loaded late.

## Changes
- Voice modules: narrator, ME, echo (ME at the end), tape women, tape 3 clinical voice, and five NPC voices (flat, child, woman, whisper, broken), each on its own system voice where the device has enough. Every NPC gets a slight pitch/rate variation and speaks quieter when further away.
- Rain loop volume is now 30% of before (`RAIN_VOL`).
- NPCs: anime-style faces (big eyes, some blank-eyed, shades, masks) with GTA-style street outfits (hoodies, jackets, skirts, caps, sneakers) and varied hair.

Controls: WASD/arrows, SHIFT run, mouse or drag to look, E take tape / hold E at the pylon, V voice, M mute.
