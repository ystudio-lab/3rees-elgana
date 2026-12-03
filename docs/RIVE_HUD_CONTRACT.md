# Rive HUD experiment — M01 arena fight (`?rive=on`)

Status: **experiment, placeholder only.** No final `.riv` exists yet. Integration is NOT complete until a `.riv` that satisfies this contract is exported and verified.

## How it works
- Opt-in only: `…/index.html?rive=on`. Without the flag nothing is loaded, no network request is made, and the DOM HUD (`#afHud`) is the only HUD.
- Scope: the M01 arena fight (`AF`). M10 and all other levels never call the adapter.
- The adapter only **reads** fight state once per frame (`AF.p.hp`, `AF.b.hp`, `AF.b.poise`, `AF.combo`, `AF.p.st`, `AF.perf`, `AF.counters`) and mirrors it into Rive inputs. It does not change game logic.
- Render path: a transparent `<canvas id="riveHud">` overlay inside the stage (sharper and cheaper than a CanvasTexture in the 3D scene; the 3D view is untouched).
- Runtime: official `@rive-app/canvas` **2.57.1** (pinned), loaded lazily from jsDelivr **only if** a valid `.riv` (magic bytes `RIVE`) is found at `assets/rive/m01_fight_hud.riv` (or `?riv=<url>`).
- Fallbacks, in order: (1) no `.riv` → clearly-labelled canvas PLACEHOLDER driven by the same data; (2) `.riv` present but runtime blocked / invalid / contract mismatch → placeholder with the reason; (3) adapter not mounted → the original DOM HUD stays visible. The DOM HUD is hidden (`body.rive-on #afHud`) only while the Rive/placeholder HUD is mounted.

## Contract for the designer
- Artboard size: **640 × 130** (aspect 640:130; the overlay keeps this ratio).
- State machine name: **`FightHUD`**
- Number inputs (set every frame):
  | name | range | meaning |
  |---|---|---|
  | `sayedHp` | 0–100 | Sayed health % |
  | `bogaHp` | 0–100 | Bo'ga health % |
  | `bogaPoise` | 0–100 | Bo'ga poise % (stagger at 100) |
  | `round` | 1–2 | 1 = phase 1, 2 = phase 2 (Bo'ga under 50% hp) |
  | `roundMax` | 2 | total rounds shown |
  | `combo` | 0+ | current hit combo |
- Trigger inputs (fired once per event):
  `hit`, `counter` (heavy hit on a wind-up), `block`, `dodge`, `perfectDodge`, `hurt`.
- Note: the current arena has no separate rounds; "round" maps to the two difficulty phases.

## Export / install
Rive editor → export `.riv` → save as `assets/rive/m01_fight_hud.riv` → open `?rive=on` and confirm the overlay says `mode: rive` (`window.__arees.riveHud()`).

## Verified so far (honest status)
- Runtime 2.57.1 loads, parses `.riv` files and drives state-machine inputs inside the game page (tested with an official Rive sample file, not a HUD).
- Placeholder renders and reacts to hit / block / dodge / perfect-dodge / hurt events and hp / poise / round / combo changes.
- Not tested: a real HUD `.riv`, real-device performance, offline/PWA caching of the runtime (it is not precached).
