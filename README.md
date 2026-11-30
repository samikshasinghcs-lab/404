# Vanta City // 404 (Station 404: The Last Transmission)
A choice-based, first-person 3D horror **404 page** (haX.baby 404 Hackathon, world: Haunted).
You followed a link that no longer exists. A dead street, a child under the last lamp, mirror cars that keep people, and a station still broadcasting. Six endings; every one has a visible **⌂ HOME** link.

`/` is a normal website (Harbor Lane Coffee, HTTP 200). **Every other URL** returns HTTP 404 and shows the Vanta City horror game.

## Play
- Tune the radio dial first (drag or arrow keys; skippable). Move WASD / left stick · Run SHIFT · Look mouse (click to lock) / drag · Interact **E** / ACT button
- **Story wheel:** pick with mouse/tap, Tab + Enter, or keys **1–4** · Flashlight **F** · Sound **M** (off by default, always has a visible toggle)
- The Static Man ("the Redirect") only moves when you are not looking at it. Keep it in view.
- Multiple storylines: radio / mirror / lone-walker openings, Mara (mercy), Eli (mirror road), the tower finale. Endings: Everyone Home · Home, Alone · The Voice in the Static · The Next Operator · The Mirror · Nowhere.

## Hosting (real HTTP 404)
Static files, no build. `404.html` is served with **status 404** for any unknown path (nested too) on Vercel, Netlify, Cloudflare Pages and GitHub Pages. `/` serves `index.html` with 200. All asset URLs are absolute or inline (favicon is a data URI), so nested missing paths never break.

Verify after deploy:
```
curl -I https://YOURSITE/this-does-not-exist     # expect 404
curl -I https://YOURSITE/a/b/c                    # expect 404
curl -I https://YOURSITE/                         # expect 200
```
## Tech
Single-file Three.js r128 (loaded from cdnjs → jsDelivr → optional local `/three.min.js` fallback; drop that file at the repo root if you want zero CDN use). Procedural textures, wet-road PBR, cube-camera reflections on mirror cars. No trackers, no network calls besides the Three.js script, no auto-playing audio.
## Accessibility
Skip-everything path: the start screen and HUD always show a Home link. Captions for every voice line, keyboard-operable wheel, `prefers-reduced-motion` disables bob/shake/flicker/grain, no jump-scare screams.
## AI disclosure
Designed and written with Claude (Anthropic) during the sprint window; the repo's earlier "Vanta City" prototype was extended and rewritten. Credit: Three.js (MIT). No other third-party assets.
