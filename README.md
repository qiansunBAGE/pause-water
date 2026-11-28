# PAUSE — 冻水跳 / Freeze & Leap

把「暂停时间冻结水流、踩着水滴往上跳」做成可玩机制的像素平台跳跃 Demo。
Zero-dependency pixel platformer — **press Shift to freeze the water, then jump on the frozen droplets.**

![frozen](docs/frozen.png)
![flow](docs/flow.png)

纯 HTML + Canvas 2D，**单文件约 27 KB，零依赖、零构建、零网络请求**。双击 `index.html` 就能玩。

---

## 玩法 / Controls

| 键 / Key | 作用 / Action |
|---|---|
| `A` `D` 或 `←` `→` | 移动 / move |
| `空格` `W` `↑` | 跳（按住更高，松手变短跳）/ jump (variable height) |
| **`Shift`**（或 `J` `K`） | **按一下冻结水流，再按一下解除** / toggle freeze |
| `R` | 重玩本关 / restart |
| `Enter` | 过关后进入下一关 / next level |

- 左上角状态胶囊显示 **FLOWING**（水流在动）或 **FROZEN**（已冻结）。
- 冻结瞬间，空中所有水滴定格，每颗变成**实体平台**，可以踩、可以垫脚。
- 解冻瞬间水珠恢复飞行，站在上面的角色会跟着掉下去。
- 冻结**没有冷却、没有能量限制**，想冻多久冻多久。
- 目标：碰到红旗过关。3 关递增（单喷口 → 双喷口 → 高低落差）。

---

## 技术要点 / How it works

### 1. 水合并渲染（metaball，零 CPU 循环）

水不是一颗颗分开的圆，而是一块连续流体：

```js
// 每颗水滴画一张径向 alpha 势场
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
// 只在水形内部填渐变 → 干净的边界
ctx.globalCompositeOperation = "source-in";
ctx.fillStyle = waterGradient;
ctx.fillRect(0, 0, W, H);
// 球形高光（不溢出轮廓）
ctx.globalCompositeOperation = "source-atop";
```

`lighter` 让相邻势场的 alpha **相加饱和** → 重叠处变成实心、自然桥接成连续水流，只有场强不足的地方才断开成独立水珠。这等价于 metaball 的数学行为，但全部交给合成器，边缘天然平滑无锯齿。

> **踩过的坑**：曾用 1/4 分辨率 `ImageData` 逐像素算场（`f = Σ r²/d²` 后阈值化），结果 ① 4 px 量化导致边缘呈齿轮状锯齿，② 30 颗水滴 × 3 万像素要 30 万次平方距离，掉帧。GPU 合成方案实测 **60.8 fps**（960×512），CPU 几乎为零。

### 2. 冻结即碰撞体

冻结时把每颗水滴转成一个 AABB 塞进 `solids` 数组，**直接复用瓦片碰撞逻辑** —— 不用写圆-矩形碰撞，「踩着水滴跳」就自然成立了。解冻时移除；若角色卡在盒子里，向上顶出。碰撞盒边长 = `r × 1.15`，与融合后的视觉尺寸对齐。

### 3. 渲染分层

- **静态层预渲染**：墙面（64 px 大砖 + 随机明暗 + 高光 + 污渍 + 顶部冷光）和平台瓷砖（2×2 tile 合成大砖 + 渐变 + 噪点）一次性画到离屏 canvas，每帧只 `drawImage`。
- **动态层**：水（metaball）、角色（三色渐变 + 墨镜反光 + 摆臂 + 落地挤压 + 软阴影）、水花粒子。
- **后处理**：冻结时青调 + 霜纹扫描线 + 边缘霜化（`filter: blur` 叠外发光）、全程暗角、落地/冻结震屏。

### 4. 手感

跳跃 `-13.6`、重力 `0.84`、加速度 `1.1`、上限 `4.3`，带 **8 帧跳跃缓冲** + **7 帧土狼时间** + 可变跳高，所以踩小水珠不会挫败。

---

## 调参 / Tuning

| 参数 | 作用 |
|---|---|
| `const FIELD = 1.80;` | 势场半径系数，**越大水越粘**（1.3 断开成珠，2.2 糊成一团） |
| `const CORE = 0.56;` | 核心实心区占比 |
| `const GRAV = 0.84;` | 重力 |
| `player.vy = -13.6;` | 跳跃初速度 |
| `const acc = 1.1, maxv = 4.3;` | 加速度 / 最大速度 |
| `const s = d.r * 1.15;` | 冻结水珠碰撞盒系数 |
| `LEVELS` | 关卡：30×16 字符网格（`#` 实心）、`emitters`（角度/初速/间隔）、`flag` 终点（960×512 世界坐标） |

### 加一关 / Adding a level

```js
{
  name: "4 — 你的关",
  tiles: [ /* 16 行，每行 30 个字符 */ ],
  emitters: [{ x: 600, y: 200, angle: 200, speed: 7.0, rate: 2 }],
  flag: { x: 880, y: 184 },
  hint: "提示文字",
}
```

---

## 运行 / Run

```bash
# 直接双击 index.html，或者：
python -m http.server 8000    # 打开 http://localhost:8000
```

无依赖、无构建步骤。Chrome / Edge / Firefox / Safari 均可。

---

## 许可 / License

MIT — 见 [LICENSE](LICENSE)。

灵感来自微信视频号上的一条 Demo（@大橘Pocket，2026-11-24）；本仓库是独立实现，未使用原视频任何素材。
