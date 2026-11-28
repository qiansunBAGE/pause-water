# PAUSE — Freeze & Leap

> Tap **Shift** to freeze the water stream mid-air, then jump across the frozen droplets.
> A pixel platformer where "stopping time" is the core mechanic.

[简体中文](README.md) ｜ **English**

![MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![no dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![single file](https://img.shields.io/badge/single--file-26KB-yellow.svg)
![fps](https://img.shields.io/badge/60fps-960%C3%97512-informational.svg)

![frozen state](docs/frozen.png)
![flowing state](docs/flow.png)

Single file, zero dependencies, zero build step, zero network requests. **Double-click `index.html` and play.**

---

## Table of contents

- [What is this](#what-is-this)
- [Controls](#controls)
- [The core trick: metaball water](#the-core-trick-metaball-water)
- [Frozen droplets are colliders](#frozen-droplets-are-colliders)
- [Render layers](#render-layers)
- [Game feel numbers](#game-feel-numbers)
- [Quick start](#quick-start)
- [Tuning](#tuning)
- [Building your own level](#building-your-own-level)
- [Roadmap](#roadmap)
- [License](#license)

---

## What is this

A side-scrolling pixel platformer where the terrain is not drawn — it is **water**:

- An emitter keeps spraying an arc of water; droplets follow ballistic arcs and burst into splashes on impact
- Tap **Shift** and every airborne droplet **freezes instantly**, each becoming a solid platform
- Jump from frozen droplet to frozen droplet to reach the flag
- Tap Shift again to unfreeze — the water resumes falling, and so do you

The whole project is **26 KB** in a single HTML file. No npm, no bundler, no external images or audio. Every pixel is computed at runtime; every sound effect is synthesized with WebAudio on the spot.

---

## Controls

| Key | Action |
|---|---|
| `A` `D` / `←` `→` | Move |
| `Space` `W` `↑` | Jump (hold for higher, release early for a short hop) |
| **`Shift`** / `J` / `K` | **Toggle freeze — tap to freeze, tap again to release** |
| `R` | Restart level |
| `Enter` | Next level after clearing |

- The status pill in the top-left reads **FLOWING** or **FROZEN**
- Freezing has **no cooldown and no energy meter** — hold it as long as you like
- 3 levels with rising difficulty: single emitter → dual emitters → big height gaps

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

`lighter` makes overlapping alphas **add and saturate**: where two fields meet they become solid and bridge into a continuous stream, while isolated droplets stay separate. That is exactly how a metaball field behaves mathematically — but the compositor does the work, so edges are inherently smooth with **no aliasing and no CPU loops**.

### The dead end I walked into first

Version one computed the field per pixel on a quarter-resolution `ImageData` buffer (`f = Σ r²/d²`, then thresholded). Two fatal problems:

1. 4-pixel quantisation produced **gear-shaped aliasing** — `imageSmoothing` could not save it
2. 30 droplets × 30k pixels ≈ **300k squared-distance tests** per frame, plus a full `putImageData` read-back

The GPU-composited version measures **60.8 fps** at 960×512 with essentially zero CPU cost.

---

## Frozen droplets are colliders

On freeze, every droplet is converted into an **axis-aligned box** pushed into a `solids` array, reusing the exact same tile collision code:

```js
for (const d of drops) {
  const s = d.r * 1.15;
  const box = { x: d.x - s, y: d.y - s, w: s*2, h: s*2, drop: d };
  solids.push(box);
  d.box = box;
}
```

They are removed on unfreeze; if the player ends up inside a box, they get nudged upward out of it. The box half-size is `r × 1.15` so it matches the rendered blob — no "I clearly missed that but I'm standing on it" moments.

---

## Render layers

| Layer | Technique |
|---|---|
| Walls | 64 px bricks, per-brick brightness jitter, top-left highlight, seam shadow, stains; a cold lamp + vertical gradient at the top |
| Platforms | 2×2 tiles merged into one brick (seams only on even boundaries), three-stop cream gradient, noise speckles |
| Water | metaball field + water gradient + spherical highlights + thickness shading at the bottom |
| Player | tri-tone gradient body, rim light, reflective sunglasses, swinging arms, landing squash, height-attenuated soft shadow |
| Post | freeze tint + frost scanlines + vignette on freeze, global vignette, screen shake on landing/freeze |

Static layers (walls + tiles) are pre-rendered to an offscreen canvas and blitted each frame; only dynamic content is redrawn.

---

## Game feel numbers

```js
const GRAV = 0.84;             // gravity
player.vy = -13.6;             // jump impulse
const acc = 1.1, maxv = 4.3;   // acceleration / max speed
```

Three details that make hopping across small droplets feel fair: an **8-frame jump buffer**, **7 frames of coyote time**, and **variable jump height** (release early for a shorter hop).

---

## Quick start

```bash
# Option 1: just double-click index.html

# Option 2: serve it locally
python -m http.server 8000
# open http://localhost:8000
```

Works in any modern browser (Chrome / Edge / Firefox / Safari). No Node, nothing to install.

---

## Tuning

Search for these in `index.html`:

| Parameter | Effect |
|---|---|
| `const FIELD = 1.80;` | Field radius multiplier — **higher makes water stickier** (1.3 separates droplets, 2.2 merges everything) |
| `const CORE = 0.56;` | Solid core ratio — higher looks thicker |
| `const GRAV = 0.84;` | Gravity |
| `player.vy = -13.6;` | Jump impulse |
| `const acc = 1.1, maxv = 4.3;` | Acceleration / max speed |
| `const s = d.r * 1.15;` | Frozen droplet collider size (larger = easier to land on) |
| `const DROP_GRAV = 0.32;` | Droplet fall acceleration |
| emitter `rate` | Frames between spawns — lower is denser and merges into a stream sooner |

---

## Building your own level

`LEVELS` is an array; each entry is one level:

```js
{
  name: "4 — your level",
  tiles: [ /* 16 rows, 30 chars each; '#' solid, '.' empty */ ],
  emitters: [{ x: 600, y: 200, angle: 200, speed: 7.0, rate: 2 }],
  flag: { x: 880, y: 184 },
  hint: "hint text",
}
```

- World space is **960×512** (30×16 tiles at 32 px)
- `emitters`: `x`/`y` nozzle position, `angle` in degrees (0 = right, 180 = left), `speed` muzzle velocity, `rate` frames per droplet
- `flag`: goal position; touching it clears the level

---

## Roadmap

- [ ] Real bloom (bright-pass + blurred add)
- [ ] Water reflections on the tiles
- [ ] Physics reaction: unfrozen water shoves the player
- [ ] Level editor (drag to generate the `tiles` string)

---

## License

MIT — see [LICENSE](LICENSE).

Inspired by a demo clip seen on WeChat Channels (@大橘Pocket, 2026-11-24). This repository is an **independent implementation** and uses none of the original footage or assets.
