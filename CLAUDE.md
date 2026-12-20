# The Great Chips Heist — project briefing

A single-page interactive 3D scene built with plain three.js (r170, loaded from jsDelivr via an import map). Everything lives in `index.html`; there is no build step.

## Run it

Browsers block loading the 3D models from `file://`, so serve the folder:

```
python3 -m http.server 8000
# then open http://localhost:8000
```

## What the scene is

A top-down view of a round-ish sand island (circle blended with a rounded square, wavy coastline) in a deep green koi-pond-style sea.

- **Crab** (`crab.glb`, CC BY 4.0, Jungle Jim): its built-in animation barely moves, so legs, claws, pincers and eye stalks are driven procedurally from pose springs (`Crab.useModel` → `rig.glb.arms/update`). A procedural crab is built too and stays hidden; it is the fallback if the GLB fails.
- **Chips packet** (`packet.glb`): geometry from a scanned packet; its original Lay's texture was removed on purpose (trademark). The artwork is our own canvas texture (`ChipsPacket.panel/uvTexture`) laid out for the model's UVs. The packet deflates as chips leave.
- **Core loop**: click packet → crab walks over and snips a tear in it (`state 'cut'`) → chips burst out of the cut → crab grabs each with a pincer, chews (crunch + crumbs), dances. 20 chips; empty → sad crab, "All gone... 😢", Refill button.
- **Sand** (`Sand` module): a displaced patch driven by a canvas "groove" map. Mouse hover / one-finger drag draws trails; crab footprints and chip impacts press dents; everything fills back in over time.
- **Water** (`Water` module): koi with tapered bodies swimming laps round the island, soft shadows, occasional darts, fleeing from the pointer; ripple rings on hover, splash on tap.
- **Sea**: CPU-animated waves + caustic shader (`CAUSTICS` GLSL string); the shore wash is a separate shader plane (`swash`) with per-stretch wave rhythm, lacy foam and damp sand.
- **Night mode** (`Night` module, moon button): soft moonlight from a top-left spotlight, stars, lavender sand, bioluminescent small blue dots in sea/sand, glowing shoreline, glowing trails/footprints. Choice saved in localStorage.
- **Props**: greeting note under a rock bottom-left (`rock.glb`), a rock bottom-right (`rock2.glb`) that slides aside when tapped to reveal an "About us" paper → tapping it opens a stone-tablet bottom sheet (`Sheet` module) with About me / Hobbies / Projects / Etc tabs. A third rock top-right (`rock3.glb`). Rocks are CC BY 4.0 by Loïc Norgeot.
- Dark stones half-sunk along the shore, grass tufts on the island edge, starfish, pebbles, shells.
- Sound effects are all WebAudio (pop, crunch, snip, chirp, sand swish, sad trombone, refill jingle, surf ambience) with a mute button.

- **Portfolio layout** (newest): the page is a light, scrollable portfolio. Top centre: two pills (dark home pill, light pill with the night and mute buttons). Then `.hero`, a 3:2 card (4:5-ish on phones) with feathered edges (CSS mask) holding the 3D canvas, speech bubble, hint arrow and Refill button. The renderer and camera size to the card (`resize()` + ResizeObserver); the camera sits further back so the pond shows, and the koi swim an oval lane fitted to the card (`Water.setLanes`). The mouse wheel scrolls the page, not the scene. Under the card: `.intro` (placeholder copy marked "Sample text") with an editable "selected text" chip and a B/I/U/emoji toolbar, then `.credits` footer (the CC BY credits now live here as well as in the About sheet).
- **About panel**: a centred, thick sheet of the torn note paper (`paper.webp`, stacked drop-shadows for thickness).

## Things to know before editing

- The **About sheet text is sample placeholder copy** (marked "Sample text: replace it with your own"). The owner still needs to supply real content.
- **Model credits must stay visible somewhere** (CC BY 4.0); they currently live in the Etc tab of the About sheet.
- The on-screen title, hint and counter are hidden by request (`#title,#hud,#help,#credit{display:none!important}`); the Refill button and mute/night buttons remain.
- Model URLs: the page first tries `/_blob/<id>` (where the hosted claude.ai artifact keeps them), then falls back to the local `.glb` files in this folder. Locally the first attempt 404s and the fallback loads — that is expected.
- `window.__chips` exposes test hooks (`sim(n)`, `stop()`, `draw()`) used for headless screenshot testing; safe to remove.
- Island shape lives in two places that must match: `coastR` (JS) and `COAST_GLSL` (shader string).

## Recent request history (for context)

Built → top-down view → GLB crab/packet + live sand → crab cuts packet → greeting note & rocks → hidden About note + bottom sheet → removed on-screen text → night mode → bioluminescent night (small dots only) → caustic sea → island with fish → koi-pond water, bigger island → rounded-square island with natural waves → shoreline softened (owner wants it very faint: the shore-wash shader's final alpha is scaled by `.35`, and the sea only thins slightly near the coast; don't make the surf/foam/night glow stronger without asking).
