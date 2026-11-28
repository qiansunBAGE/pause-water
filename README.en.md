# PAUSE — Freeze & Leap

> Tap **Shift** to freeze the water stream mid-air, then jump across the frozen droplets.
> A platformer built around "stopping time" — **keyboard on PC, virtual buttons on phones**.

[简体中文](README.md) ｜ **English**

### ▶ [Play it in your browser](https://qiansunbage.github.io/pause-water/)

![MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![no dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![single file](https://img.shields.io/badge/single--file-39KB-yellow.svg)
![levels](https://img.shields.io/badge/levels-7-orange.svg)
![mobile](https://img.shields.io/badge/mobile-touch%20ready-success.svg)

![frozen state](docs/frozen.png)
![touch UI](docs/touch.png)

One HTML file, zero dependencies, zero build step, zero network requests. **Double-click `index.html` and play** — it works the same in a phone browser.

---

## Contents

- [What is this](#what-is-this)
- [Controls](#controls)
- [PC and touch](#pc-and-touch)
- [Levels](#levels)
- [The core trick: metaball water](#the-core-trick-metaball-water)
- [Frozen droplets are colliders](#frozen-droplets-are-colliders)
- [What's new in v4.0](#whats-new-in-v40)
- [Game feel numbers](#game-feel-numbers)
- [Quick start](#quick-start)
- [Tuning](#tuning)
- [Building your own level](#building-your-own-level)
- [Roadmap](#roadmap)
- [License](#license)

---

## What is this

A side-scrolling platformer where the terrain is not drawn — it is **water**:

- An emitter sprays an arc of water; droplets follow ballistic arcs, burst into splashes and leave wet marks
- Tap **Shift** (or the bottom-right button on touch) and every airborne droplet **freezes instantly**, becoming a solid platform
- Hop from frozen droplet to frozen droplet to reach the flag
- Tap again to unfreeze — the water resumes falling, and so do you

The whole game is **39 KB** in a single HTML file: no npm, no bundler, no external images or audio. Every pixel is computed at runtime; every sound is synthesised with WebAudio.

---

## Controls

| Key | Action |
|---|---|
| `A` `D` / `←` `→` | Move |
| `Space` `W` `↑` | Jump (hold higher, release early for a short hop) |
| **`Shift`** / `J` / `K` | **Toggle freeze** |
| `R` | Restart level |
| `M` | Re-pick keyboard / touch |
| `F` | Show FPS and entity counts |

- Freezing has **no cooldown and no energy meter**
- The pill in the top-left reads **FLOWING** or **FROZEN**
- The top-right shows level progress `x / 7`

---

## PC and touch

**Pick an input mode on first launch** — the choice is stored in `localStorage` and reused next time:

| Choice | Controls |
|---|---|
| ⌨ **Keyboard** | A/D move, Space jump, Shift freeze |
| 👆 **Touch** | Bottom-left `←` `→` to move; bottom-right `↑` to jump, with the big **freeze** button above it |

Left thumb steers, right thumb jumps and freezes. The buttons handle **multiple pointers**, so you can hold a direction and tap freeze at the same time. Portrait phones get a "rotate your device" hint, since a 16:9 side-scroller is tiny in portrait.

---

## Levels

| # | Name | Idea |
|---|---|---|
| 1 | First Drop | Learn the mechanic, single emitter |
| 2 | Staircase | Use the second stream as a step |
| 3 | Upstream | Wait until the stream reaches the right height |
| 4 | Crossfire | Two streams cross — choose which segment to freeze |
| 5 | The Long Jump | Too wide to jump, walk on the water |
| 6 | The Shaft | An upward jet becomes a ladder once frozen |
| 7 | Home | Three emitters, everything at once |

Clearing a level shows a results card; finishing the last one shows a "all clear" card and loops back to level 1.

---

## The core trick: metaball water

The water is not a pile of separate circles — it is one **continuous fluid body**. Each droplet is drawn as a radial alpha field, then composited:

```js
// 1) radial field per droplet; 'lighter' makes neighbouring fields add up
ctx.globalCompositeOperation = "lighter";
for (const q of drops) {
  const g = ctx.createRadialGradient(q.x, q.y, 0, q.x, q.y, q.r * FIELD);
  g.addColorStop(0,    "rgba(255,255,255,1)");
  g.addColorStop(CORE, "rgba(255,255,255,0.97)");
  g.addColorStop(0.80, "rgba(255,255,255,0.46)");
  g.addColorStop(1,    "rgba(255,255,255,0)");
  ctx.fillStyle = g;
  ctx.beginPath(); ctx.arc(q.x, q.y, q.r * FIELD, 0, 7); ctx.fill();
}

// 2) fill the water gradient only inside that shape -> clean silhouette
ctx.globalCompositeOperation = "source-in";
ctx.fillStyle = waterGradient;
ctx.fillRect(0, 0, W, H);

// 3) spherical highlights, clipped to the shape
ctx.globalCompositeOperation = "source-atop";
```

`lighter` makes overlapping alphas **add and saturate**: where fields meet they become solid and bridge into a continuous stream, while isolated droplets stay separate. That is exactly how a metaball field behaves — but the compositor does the work, so edges are inherently smooth with **no aliasing and no CPU loops**.

### The dead end I walked into first

Version one computed the field per pixel on a quarter-resolution `ImageData` buffer (`f = Σ r²/d²`, then thresholded). Two fatal problems:

1. 4-pixel quantisation produced **gear-shaped aliasing** — `imageSmoothing` could not save it
2. 30 droplets × 30k pixels ≈ **300k squared-distance tests** per frame, plus a full `putImageData` read-back

The GPU-composited version measures **60 fps** at 960×512 with essentially zero CPU cost.

---

## Frozen droplets are colliders

On freeze, every droplet becomes an **axis-aligned box** pushed into a `solids` array, reusing the tile collision code:

```js
for (const d of drops) {
  const s = d.r * 1.15;
  solids.push({ x: d.x - s, y: d.y - s, w: s*2, h: s*2, drop: d });
}
```

Boxes are removed on unfreeze, and the player is nudged out if it ended up inside one. The half-size is `r × 1.15` so it matches the rendered blob.

---

## What's new in v4.0

| Feature | Notes |
|---|---|
| **Dual input** | Keyboard or touch picked at launch; virtual buttons with multi-touch |
| **7 levels** | Up from 3, each with one new idea |
| **Real bloom** | Half-res bright buffer + blur, added back with `lighter` |
| **Wet marks** | Splashes leave a 1.5 s reflective spot on the floor |
| **Unfreeze shove** | Water pressing on you pushes you away and lifts you |
| **Result screens** | Clear / all-clear cards, auto-advance after 2 s |
| **Portrait hint** | Tells phone users to rotate |

---

## Game feel numbers

```js
const GRAV = 0.84;             // gravity
player.vy = -13.6;             // jump impulse
const acc = 1.1, maxv = 4.3;   // acceleration / max speed
```

An **8-frame jump buffer**, **7 frames of coyote time** and **variable jump height** make hopping between small droplets feel fair.

---

## Quick start

```bash
# Option 1: double-click index.html

# Option 2: serve locally
python -m http.server 8000
# open http://localhost:8000
```

To test on a phone: run the server on your PC and open `http://<pc-ip>:8000` on the phone (same Wi-Fi).

---

## Tuning

| Parameter | Effect |
|---|---|
| `const FIELD = 1.80;` | Field radius multiplier — higher makes water stickier (1.3 separates droplets, 2.2 merges everything) |
| `const CORE = 0.56;` | Solid core ratio |
| `const GRAV = 0.84;` | Gravity |
| `player.vy = -13.6;` | Jump impulse |
| `const acc = 1.1, maxv = 4.3;` | Acceleration / max speed |
| `const s = d.r * 1.15;` | Frozen collider size (larger = easier to land on) |
| `const DROP_GRAV = 0.32;` | Droplet fall acceleration |
| emitter `rate` | Frames between spawns |
| CSS `--u` | Single UI unit (= canvas width / 100); everything scales from it |

---

## Building your own level

`LEVELS` is an array; each entry is one level:

```js
{
  name: "8 — your level", subtitle: "Your Level",
  tiles: [ /* 16 rows, 30 chars each; '#' solid */ ],
  emitters: [{ x: 600, y: 200, angle: 200, speed: 7.0, rate: 2 }],
  flag: { x: 880, y: 184 },
  hint: "hint text",
}
```

- World space is **960×512** (30×16 tiles at 32 px)
- `emitters`: `x`/`y` nozzle, `angle` in degrees (0 = right, 180 = left, 270 = up), `speed`, `rate`
- `flag`: put it at a height the player can actually stand at (roughly platform top − 19), otherwise it is unreachable

---

## Roadmap

- [x] Real bloom
- [x] Wet marks
- [x] Unfreeze physics reaction
- [x] Mobile touch controls
- [ ] Level editor (drag to generate the `tiles` string)
- [ ] Timer and fewest-freeze leaderboard
- [ ] Audio toggle / full BGM

---

## License

MIT — see [LICENSE](LICENSE).

Inspired by a demo clip seen on WeChat Channels (@大橘Pocket, 2026-11-24). This repository is an **independent implementation** and uses none of the original footage.
