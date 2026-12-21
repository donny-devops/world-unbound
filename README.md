# World Unbound

A 3D open-world action-sandbox **mobile game** (iOS + Android) inspired by the open-world
crime/sandbox genre, expanded to a "global" scale: multiple connected regions, civilians +
military NPCs, enterable vehicles of every type (cars, trucks, bikes, buses, tanks,
helicopters, jets, boats), a 5-star wanted/heat system, and starter missions.

> **Original IP.** No GTA / Rockstar names, logos, characters or assets. "World Unbound" is
> the project's own identity.

> **Repository status:** the source code is not in this repository yet. Right now it holds
> only this README and the GPL-3.0 `LICENSE`. The layout, commands, and engine contracts
> below describe the project as it is developed on the Abacus platform. They will apply
> here once the `react_native_space/` tree is pushed, so the commands below won't work
> on a fresh clone of this repo until then.

---

## Architecture at a glance

The game is a self-contained **three.js web bundle** running inside a `react-native-webview`.
React Native is a thin host; all gameplay lives in the bundle.

```
react_native_space/
├─ app/                      # expo-router screens
│  ├─ index.tsx              #   title screen
│  ├─ game.tsx               #   game host screen
│  └─ _layout.tsx            #   router layout
├─ src/host/GameHost.tsx     # mounts the WebView, bridges messages/haptics
├─ assets/game/gameHtml.ts   # GENERATED bundle string (do not edit by hand)
└─ game/                     # the game
   ├─ core/                  #   pre-debugged engine — DO NOT EDIT
   │                         #   (GL host, loop, input, controls, collide,
   │                         #    contact, bridge, lifecycle, diagnostics, ...)
   ├─ scenes/                #   the actual game — EDIT HERE
   │  ├─ main.js             #     entry scene
   │  ├─ world.js            #     regions / terrain
   │  ├─ vehicles.js         #     vehicle classes & handling
   │  ├─ player.js           #     player character
   │  ├─ npc.js              #     civilians, police, military
   │  ├─ missions.js         #     starter missions
   │  └─ hud.js              #     minimap, health, heat, cash, objective
   ├─ vendor/                #   three.js + cannon-es (vendored — keep committed)
   ├─ bundle.py              #   compiles scenes → assets/game/gameHtml.ts
   └─ check.py               #   headless playtest + verification
```

Why a WebView instead of `expo-gl`: it reaches a working, debuggable game in far fewer
iterations — GL failures there surface as real errors instead of a silent black screen.
`three/examples/jsm/...`, addons and bundled libraries all work normally inside the bundle.

---

## Getting started

```bash
cd react_native_space
yarn install          # install deps (Yarn 4 / Expo SDK 58)
yarn web              # run the web preview (the game plays best in landscape)
```

Install Expo packages with `yarn expo install <pkg>` — never plain `npm install` for Expo
deps, and never pin a version suffix on `expo install`.

> There is **no Expo Go / QR preview** for this app (it is built without an Expo account).
> Use the web preview, or build a native binary (below).

---

## Working on the game (the loop that matters)

All gameplay edits go in `game/scenes/*`. After **any** change under `game/`:

```bash
cd game

# 1. Rebundle — the app imports the generated string, not your source.
#    Nothing takes effect until you run this.
python3 bundle.py --scene main --ts ../assets/game/gameHtml.ts

# 2. Verify by RUNNING, not by reading (~2 min; run detached if needed).
python3 check.py --scene main

# 3. LOOK at the frames it writes:
#    game/dist/main-frame-filmstrip.png   (six moments of one run)
#    game/dist/main-frame.png             (one frame with the UI)
```

Type-check the app before committing:

```bash
cd react_native_space
yarn tsc --noEmit
```

---

## Engine contracts (don't reinvent these)

- **Controls** — `core/controls.js` (`attachControls`) draws the joystick/buttons **and** owns
  their hit areas. Don't declare hit regions by hand.
- **Movement** — `core/motion.js` (`walkDirection`, `tankDrive`, `steer`, `followCam`).
  Invert the forward axis exactly once.
- **Collision / pickups** — `core/collide.js` + `core/contact.js`; call `.resolve()` /
  `.step()` every frame after movement, passing the **previous** position.
- **App bridge** — `core/bridge.js` (`bridge.save`, `bridge.haptic`, `bridge.notify`).
  Never call `window.ReactNativeWebView.postMessage` directly.
- `getState()` must be truthful: declare `view` and report a progress number; the HUD and the
  reported progress read the same values.

The full rules will live in `game/README.md` and `.github/copilot-instructions.md`
once the source tree is pushed (neither file is in this repository yet).

---

## Building native binaries

This repo is developed on the Abacus platform. Native builds (Android APK/AAB, iOS
TestFlight) are produced from the **Deploy** button there, not from local `eas` commands.
Don't edit `eas.json` or change the `expo` SDK version — the build toolchain is pinned to them.

---

## Scope & constraints

- **Mobile only** (iOS / Android). PC / Steam / console are out of scope for this repo.
- Arcade-style action, **no gore**. All user-facing text in **English**.
- Target mid-range phones: low-poly geometry, keep the frame loop light.

## Known gaps (good first issues)

- **Audio** is stubbed — no real engine / gunfire / siren / music playback yet.
- **NPC combat** — NPCs chase but deal no damage.
- **Mission waypoints** — markers show on the minimap but pathfinding is simplified.

## License

See [LICENSE](./LICENSE).
