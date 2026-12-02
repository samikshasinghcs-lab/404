# 404 // VANTA CITY

**A 404 page that refuses to be a dead end.**

A missing URL on the Fresh Coffee site opens a playable, narrated 3D horror experience. Explore a rain-soaked city, uncover the tapes, make difficult choices, and find out whether you escape with a **200** ending—or remain lost in **404**.

<p align="center">
  <a href="https://fresh-coffee-vexora-b9e7.vercel.app/this-does-not-exist-404-test"><strong>▶ PLAY VANTA CITY</strong></a>
</p>

---

## The experience

Most 404 pages tell you that a page could not be found. VANTA CITY turns that missing page into somewhere to go.

- **Explore:** move through a dark, rain-soaked city and search for three tapes.
- **Discover:** talk to survivors and piece together the story.
- **Survive:** keep the entity in sight. It moves when you look away.
- **Choose:** your decisions shape hidden values—mercy, truth, control, and trust.
- **Escape:** reach the signal beacon and make the final choice.

There are **nine possible endings**. Your discovered endings are remembered in your browser.

## A 404 that changes the site

The experience connects the horror story to the Fresh Coffee homepage:

- Reach a **200** ending and the Midnight Roast card becomes a free “signal found” special.
- Reach only **404** endings and the homepage takes on subtle glitches: a distorted headline, a 24:04 clock, and a sold-out card.

Finish a run, return home, and see what changed.

## The entity

The entity advances when it is outside your view. Look directly at it to make it freeze—but keeping it in sight comes with a cost.

You have three **flares**. Use `F` or the on-screen FLARE button to make the entity recoil and become temporarily stunned. Flares can be replenished by collecting tapes, making field decisions, and after a death. The final transmission at the beacon takes time, so be ready to hold your ground.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Move | `WASD` / arrow keys | On-screen movement pad |
| Look | Mouse | Drag to look |
| Run | `Shift` | On-screen controls |
| Interact | `E` | Hold the action button |
| Use a flare | `F` | FLARE button |
| Toggle voice | `V` | Voice control |
| Mute audio | `M` | Sound control |
| Render quality | `Q` (high/low) | — |

At the beacon, hold the interaction action to continue the final transmission.

## Designed as a real 404

VANTA CITY is served through the site's root `404.html`, so missing paths can open the experience while retaining a genuine HTTP 404 response.

- A persistent **Back to Fresh Coffee** and **Back** bar keeps navigation available.
- A no-JavaScript fallback provides a plain message and a route home.
- A clear fallback appears if WebGL or the 3D engine cannot start.
- Reduced-motion preferences are respected.
- Sound and voice can be toggled.

## How to unlock all 9 endings

Every run starts fresh, but the game saves your discovered endings in your browser. To reach the normal finale, complete the three marked field decisions, collect the three tapes, and reach the red signal beacon. At the beacon, choose **Cut the line**, **Turn and face it**, or **Hold the light** as described below.

The first six endings are determined by your field-decision scores. The game checks them in this order, so follow one recipe at a time and avoid extra choices that add conflicting scores.

| Ending | Name | How to get it |
|---|---|---|
| **1/9** | **THE LOOP** | At the three marked decision stations, choose **Restore the names** (truth) at the Flooded Archive, **Keep moving** (control) at the Shelter, and **Break the relay** (mercy) at the Signal Room. Do not take extra NPC choices that add truth, control, mercy, or trust. At the beacon, choose **Cut the line**. |
| **2/9** | **THE WITNESS** | Choose **Restore the names** at the Flooded Archive and **Broadcast the truth** at the Signal Room. At the Shelter, choose **Keep moving**. Avoid trust choices. At the beacon, choose **Cut the line**. |
| **3/9** | **ASHES OF MERCY** | Choose **Leave a handwritten note** at the Flooded Archive and **Break the relay** at the Signal Room. At the Shelter, choose **Keep moving**. Avoid extra mercy or trust choices. At the beacon, choose **Cut the line**. |
| **4/9** | **THE HUMAN ROUTE** | Earn at least **2 trust** and **1 mercy**. One reliable route: choose **Leave a handwritten note** at the Flooded Archive; choose **Promise protection** at the Shelter; then talk to the Umbrella Woman and choose **“You were never a number.”** At the Signal Room, choose **Take control**. At the beacon, choose **Cut the line**. |
| **5/9** | **THE OPEN FREQUENCY** | Earn at least **2 truth** and **1 trust**. Choose **Restore the names** at the Flooded Archive and **Broadcast the truth** at the Signal Room. At the Shelter, choose **Keep moving**. Then talk to the Umbrella Woman and choose **“You were never a number.”** At the beacon, choose **Cut the line**. |
| **6/9** | **THE NEW OPERATOR** | Earn at least **2 control**. Choose **Erase the terminal** at the Flooded Archive and **Take control** at the Signal Room. The Shelter choice can be **Keep moving**. At the beacon, choose **Cut the line**. |

### The final-choice endings

Endings **7–9** are selected directly at the beacon. Complete the three field stations first so you can reach the final choice.

| Ending | Name | How to get it |
|---|---|---|
| **7/9** | **THE RELEASE** | First, learn a name from an NPC: talk to the Child at the Kerb and choose **Ask what the Voice looks like**, the Night Operator and choose **Ask who ran the station**, or the Whisperer and choose **Ask for the name**. Each of these reveals a name. Next, trigger the entity's close-up reveal twice by looking directly at it when it gets close (each reveal adds to the hidden look count). At the beacon, choose **Turn and face it**. |
| **8/9** | **THE STARE** | Reach the beacon and choose **Turn and face it** without meeting both requirements for Ending 7 (learning a name and building the required look count). |
| **9/9** | **THE KEEPER** | Reach the beacon and choose **Hold the light**. |

**Important:** At the beacon, **Cut the line** uses your accumulated truth/mercy/control/trust scores. **Turn and face it** checks the special name-and-reveal conditions for Ending 7; otherwise it gives Ending 8. **Hold the light** gives Ending 9.

**Tip:** If you want a clean collection run, avoid talking to extra survivors unless the recipe asks you to. Their dialogue choices can change your hidden route scores. If you die four times in one run, the game also triggers Ending 2 automatically.

## Built with

- **Three.js r128** — 3D scene and rendering (CDN-loaded with fallbacks)
- **HTML, CSS, and vanilla JavaScript** — interface and game logic
- **WebGL** — graphics
- **Web Audio API** — sound
- **Web Speech API** — voice

The experience is a single-file implementation with no build step. It requires an internet connection for the 3D engine CDN and a WebGL-capable browser.

## Run locally

1. Clone this repository.
2. Serve the repository root with a local web server, for example:

   ```bash
   python3 -m http.server 8000
   ```

3. Open a path that does not exist, such as `http://localhost:8000/this-does-not-exist`.

## Deploy

### Vercel

Keep `404.html` in the project root and deploy the repository. Vercel uses the root custom 404 page for missing routes.

### GitHub Pages

Keep `404.html` and `.nojekyll` in the repository root. GitHub Pages can serve the custom page for missing paths.

---

*404 is an address that doesn't exist. VANTA CITY is what you find there.*
