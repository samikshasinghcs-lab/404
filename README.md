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

## Endings (ENDING n/3)
1. **ME NOT FOUND** — hold the signal without meeting the conditions below. You become one of the NPCs.
2. **THE LOOP** — get caught 4 times. Black screen, the road resets.
3. **SIGNAL HOME (200)** — collect all 3 tapes, keep the entity in view for ~8+ seconds in total, then hold the signal. You're safe; the button goes to `/`.

A rotating 4D tesseract (hypercube) illusion plays behind the start screen and every ending. Found endings are remembered in localStorage.
Preview an ending: `404.html?ending=1`, `?ending=2` or `?ending=3`.

## v2 additions
- **It's behind you — and it's staring.** Every ~1 min (first at ~26s) the Voice warns "It's right behind you." The entity then appears standing ~4 m behind you, frozen. Turn around and it was already looking at you (head tilted, eyes lit, red flash, "IT WAS ALREADY LOOKING AT YOU").
- **NPC interactions:** walk up to a person → `E · TALK`. 6 characters, 3 choices each, with consequences (befriend, learn the operator's name, slow the entity, sacrifice an NPC as a lure, provoke a stalk).
- **Branching story:** story-site choices + NPC choices feed `mercy / truth / control / trust` and hidden flags (`name`, `ally`, `cruel`). At the beacon, a final decision: Cut the line / Turn and face it / Hold the light.
- **9 endings** (3 new: THE RELEASE, THE STARE, THE KEEPER). Release needs the operator's name + enough time spent looking at it.
- **Visuals:** upgraded entity (coat, antenna, glowing eyes), drifting dust motes, colour grade, scanlines that intensify with fear, NPC "talk" marker.
