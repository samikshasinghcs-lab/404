# 404 // VANTA CITY

**A 404 page that refuses to be a dead end.**
A broken link on the Fresh Coffee site drops you into a narrated 3D horror story. Start in a car, survive the crash, hear a rescue call cut out, and follow the city map to the survivors before deciding whether this page stays a 404 or becomes a **200**.

**Try it:** open `/midnight-roast` (linked from the menu), or any URL that doesn't exist.

## The idea
Most 404 pages apologise and point you home. This one treats the error as a place.
- The broken path you typed is shown on screen as the "address that doesn't exist".
- A permanent bar at the top always offers **Back to Fresh Coffee** and **Back**, so nobody is trapped.
- Some endings end as **404** (you stay lost). Others end as **200** (you find the way home).

## The 404 changes the site
The game remembers which endings you reached, and the coffee shop homepage reacts. Reach a **200** ending and the Midnight Roast card becomes a free "signal found" special. Reach only **404** endings and the homepage turns subtly wrong (glitching headline, a 24:04 clock, a sold-out card). Play, then return to the homepage.

## The entity and the flares
Something is following you. It only moves when you are **not** looking at it, and the moment you look away it lunges closer. Keep it in view and it freezes, but staring has a cost. You have three **flares** (`F`, or the FLARE button on mobile): fire one when it is close and it recoils and is stunned. Flares are refilled by collecting tapes, making field decisions, and after a death. At the beacon, the final transmission takes longer and the entity surges, so you have to hold your ground and fight it back. `Q` toggles high/low render quality on desktop.

## Why it works as a 404 page
- Real 404 behaviour: served from `404.html` by the host, so missing URLs keep a genuine 404 status.
- Always escapable: Home and Back are visible from the first second, before the game starts.
- Respects the brand: the main site is a calm coffee shop; the 404 is its dark mirror.
- Accessible fallbacks: works without JavaScript (plain message + link home), shows a clear error if WebGL or the 3D engine fails, honours reduced-motion, and has sound and voice toggles.

## Gameplay
The opening is a first-person drive that ends in a crash. The player's eyes blink shut and open; a Vanta City dispatch operator reaches the car, the transmission breaks off mid-sentence, and a second voice takes over. Tap **GET OUT OF THE CAR** to see one continuous cinematic pull-in toward the wreck as the character exits, then return to first person.

A live minimap shows nearby streets, uncollected tapes, survivors, and the active story location. Its red marker and the compass point to the current objective: the Flooded Archive, the Shelter, the Signal Room, then the beacon. NPCs can be approached and interacted with; their choices use one shared mobile-safe button handler. Talk to the survivors, collect 3 tapes, avoid or face the entity, and make a final choice at the signal beacon. Choices feed hidden values (mercy, truth, control, trust) that decide the ending. Your discovered endings are remembered in your browser (`ENDINGS FOUND x/9`).

**Controls:** WASD / arrows move, mouse looks, Shift runs, E interacts (hold at the beacon), V toggles voice, M mutes. On mobile: on-screen pad, drag to look, tap the action button to talk or investigate, and hold it at the beacon.

## Built with
Three.js (r128, loaded from a CDN with two fallbacks), vanilla HTML/CSS/JS, WebGL, Web Audio and the Web Speech API. Single file, no build step.

## Run / deploy
- **GitHub Pages:** keep `404.html` and `.nojekyll` in the repo root. Pages serves it for any missing path.
- **Vercel:** `404.html` in the root is used automatically.
- **Local:** serve the folder (for example `python3 -m http.server`) and open any non-existent path.
Requires internet (3D engine from CDN) and a WebGL-capable browser.

*404 is an address that doesn't exist. VANTA CITY is what you find there.*
