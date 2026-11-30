# VANTA CITY // 404 — The Last Transmission

> **A missing page. A lost signal. Something standing behind you.**

VANTA CITY is an atmospheric, browser-based survival narrative hidden inside a 404 page. Explore a rain-soaked city, uncover fragments of a transmission, meet its inhabitants, and make choices that shape how the story ends.

This isn't the page you were looking for. But you might not want to leave.

## Enter the city

When a URL leads nowhere, VANTA CITY turns the error into an experience: a dark, cinematic 3D environment where the lost signal becomes a story of memory, trust, fear, and survival.

- **Explore:** Navigate a strange city and follow the signal.
- **Investigate:** Find and collect three tapes.
- **Interact:** Talk to six characters and choose how to respond.
- **Survive:** Watch for the entity—and decide when to face it.
- **Choose:** Your decisions influence the story and its endings.

## Gameplay

| Mechanic | Description |
| --- | --- |
| Exploration | Move through the environment, follow the signal, and discover story clues. |
| Tape collection | Find three tapes to uncover more of the transmission. |
| NPC conversations | Meet six characters, each with branching dialogue and consequences. |
| Choice system | Choices influence hidden story values, flags, alliances, and outcomes. |
| The entity | A presence that stalks the player, reacts to the experience, and can be confronted. |
| Signal beacon | Reach the beacon and make your final decision. |

### Controls

**Desktop**
- `W A S D` / Arrow keys — Move
- Mouse — Look around
- `Shift` — Run
- `E` — Interact / collect / hold at the beacon
- `V` — Toggle narrator voice
- `M` — Mute / unmute sound

**Mobile**
- On-screen directional controls — Move
- Touch and drag — Look around
- Hold the on-screen action button — Interact

## The story

The city is quiet, but it isn't empty. Follow a signal through the streets, listen to what the people left behind have to say, and collect the tapes scattered through the environment.

Your decisions feed a branching narrative system built around hidden values—including **mercy, truth, control, and trust**—and flags that can alter what happens later. At the beacon, the story asks what you'll do with the signal.

## Endings

There are multiple outcomes. Your actions, discoveries, time spent watching the entity, and choices throughout the experience can affect which ending you reach.

- **ME NOT FOUND**
- **THE LOOP**
- **SIGNAL HOME (200)**
- **THE RELEASE**
- **THE STARE**
- **THE KEEPER**

Some endings are condition-based; not every route is revealed on a first playthrough.

## Features

- Immersive 3D environment powered by Three.js
- Atmospheric visuals, scanlines, film grain, lighting and cinematic effects
- Ambient audio and a multi-voice narration system
- NPC dialogue with branching responses
- Story choices and consequence tracking
- A stalking entity and encounter mechanics
- Three collectible tapes
- Multiple endings
- Mobile-friendly controls
- Sound and voice controls
- Reduced-motion support
- Home and back navigation for a real 404 experience
- Graceful fallback for unavailable JavaScript or WebGL

## Play & deployment

VANTA CITY is designed to be served as a site's **404 error page**. Deploy `404.html` as your host's custom not-found page rather than replacing your homepage.

For a real 404 integration, configure your host to serve this file for missing routes while preserving the HTTP 404 status. Hosting configuration varies by platform.

### Local preview

Serve the file from a local web server and open it in a browser. Because the game uses WebGL and loads its 3D engine from a CDN, an internet connection and a browser with WebGL support are required.

## Technology

- Three.js — 3D rendering
- HTML, CSS and JavaScript
- WebGL

---

*404 is an address that doesn't exist. VANTA CITY is what you find there.*
