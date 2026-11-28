# PAUSE — 冻水跳

> 按一下 **Shift** 冻结空中的水流，踩着冻住的水滴往上跳。
> 一个把「时间停止」做成核心玩法的像素平台跳跃 Demo。

**简体中文** ｜ [English](README.en.md)

![MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![no dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![single file](https://img.shields.io/badge/single--file-26KB-yellow.svg)
![fps](https://img.shields.io/badge/60fps-960%C3%97512-informational.svg)

![冻结状态](docs/frozen.png)
![流动状态](docs/flow.png)

单文件、零依赖、零构建、零网络请求。**双击 `index.html` 就能玩。**

---

## 目录

- [这是什么](#这是什么)
- [玩法](#玩法)
- [核心机制：水合并渲染](#核心机制水合并渲染metaball)
- [冻结即碰撞体](#冻结即碰撞体)
- [渲染分层](#渲染分层)
- [手感参数](#手感参数)
- [快速开始](#快速开始)
- [调参](#调参)
- [自己加关卡](#自己加关卡)
- [Roadmap](#roadmap)
- [License](#license)

---

## 这是什么

一个像素风横版平台游戏，但地形不是画出来的，是**水**：

- 场景里的喷口持续喷出一道弧形水柱，水滴按抛物线飞、落地炸成水花
- 按一下 **Shift**，空中所有水滴**瞬间定格**，每颗变成一块**实体平台**
- 踩着冻住的水滴往上跳，跳到高处碰红旗过关
- 再按一下 Shift 解冻，水继续流，站在上面的你会掉下去

整个项目 **26 KB**，一个 HTML 文件，没有 npm、没有打包器、没有外部图片或音频。所有画面由代码现算，所有音效由 WebAudio 现场合成。

---

## 玩法

| 键 / Key | 作用 |
|---|---|
| `A` `D` / `←` `→` | 移动 |
| `空格` `W` `↑` | 跳（按住跳得高，松开变短跳） |
| **`Shift`** / `J` / `K` | **按一下冻结水流，再按一下解除** |
| `R` | 重玩本关 |
| `Enter` | 过关后进入下一关 |

- 左上角状态胶囊显示 **FLOWING**（水流在动）或 **FROZEN**（已冻结）
- 冻结**没有冷却、没有能量限制**，想冻多久冻多久
- 共 3 关，难度递增：单喷口 → 双喷口 → 高低落差

---

## 核心机制：水合并渲染（metaball）

水不是一颗颗分开的圆，而是**一整块连续流体**。做法是把每颗水滴画成一张「径向 alpha 势场」，再用合成模式叠加：

```js
// 1) 每颗水滴的势场，lighter 让相邻场强相加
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

// 2) 只在水形内部填水体渐变 → 干净的边界
ctx.globalCompositeOperation = "source-in";
ctx.fillStyle = waterGradient;
ctx.fillRect(0, 0, W, H);

// 3) 球形高光（source-atop 保证不溢出轮廓）
ctx.globalCompositeOperation = "source-atop";
```

`lighter` 让相邻势场的 alpha **相加饱和**：重叠处变成实心、自然桥接成连续水流，只有场强不足的地方才断开成独立水珠——这正是 metaball 的数学行为，但全部交给合成器，边缘天然平滑，**零锯齿、零 CPU 循环**。

### 走过的弯路

第一版是 1/4 分辨率 `ImageData` 逐像素算场（`f = Σ r²/d²` 后阈值化），两个致命问题：

1. 4 px 量化 → 边缘呈**齿轮状锯齿**，`imageSmoothing` 也救不回来
2. 30 颗水滴 × 3 万像素 = **30 万次平方距离**，还要每帧 `putImageData` 回读，帧率吃不消

换成 GPU 合成方案后实测 **60.8 fps**（960×512），CPU 占用几乎为零。

---

## 冻结即碰撞体

冻结的瞬间，把每颗水滴**转成一个 AABB** 塞进 `solids` 数组，直接复用瓦片碰撞那套代码：

```js
if (!frozen) {
  frozen = true;
  for (const d of drops) {
    const s = d.r * 1.15;
    const box = { x: d.x - s, y: d.y - s, w: s*2, h: s*2, drop: d };
    solids.push(box);
    d.box = box;
  }
}
```

解冻时移除；如果角色正好卡在某个冻结块里，向上顶出来（`placePlayerOutOfSolids`）。碰撞盒边长取 `r × 1.15`，与融合后的视觉尺寸对齐，不会出现「看着没踩到却站住」。

---

## 渲染分层

| 层 | 做法 |
|---|---|
| 墙面 | 64 px 大砖，每块随机明暗 + 左上高光 + 砖缝阴影 + 污渍，顶部一盏冷色灯光 + 渐变压暗 |
| 平台 | 2×2 tile 合成大瓷砖（只在偶数边界画缝），米白三段渐变 + 噪点颗粒 |
| 水 | metaball 势场 + 水体渐变 + 球形高光 + 底部厚度阴影 |
| 角色 | 三色渐变身体 + 顶部边缘光 + 墨镜镜片反光 + 摆臂 + 落地挤压 + 地面软阴影（按高度衰减） |
| 后处理 | 冻结时青调 + 霜纹扫描线 + 边缘霜化、全程暗角、落地/冻结震屏 |

静态层（墙面 + 地砖）预渲染到离屏 canvas，每帧只 `drawImage`，动态部分才重绘。

---

## 手感参数

```js
const GRAV = 0.84;             // 重力
player.vy = -13.6;             // 跳跃初速度
const acc = 1.1, maxv = 4.3;   // 加速度 / 最大速度
```

平台上手感的三个细节：**8 帧跳跃缓冲**（落地前按跳也算）、**7 帧土狼时间**（刚离开平台还能跳）、**可变跳高**（早松键就跳得矮）。所以踩小水珠不会挫败。

---

## 快速开始

```bash
# 方式 1：双击 index.html

# 方式 2：起个本地静态服务
python -m http.server 8000
# 打开 http://localhost:8000
```

现代浏览器都行：Chrome / Edge / Firefox / Safari。不需要 Node，不需要安装任何东西。

---

## 调参

在 `index.html` 里搜这几个位置：

| 参数 | 作用 |
|---|---|
| `const FIELD = 1.80;` | 势场半径系数，**越大水越粘**（1.3 断开成珠，2.2 糊成一团） |
| `const CORE = 0.56;` | 核心实心区占比，越大水越「稠」 |
| `const GRAV = 0.84;` | 重力 |
| `player.vy = -13.6;` | 跳跃初速度 |
| `const acc = 1.1, maxv = 4.3;` | 加速度 / 最大速度 |
| `const s = d.r * 1.15;` | 冻结水珠碰撞盒系数（越大越好踩） |
| `const DROP_GRAV = 0.32;` | 水滴下坠加速度 |
| 喷口 `rate` | 水滴生成间隔，越小越密、越容易连成水流 |

---

## 自己加关卡

`LEVELS` 是一个数组，每项就是一关：

```js
{
  name: "4 — 你的关",
  tiles: [ /* 16 行，每行 30 个字符；'#' 实心，'.' 空 */ ],
  emitters: [{ x: 600, y: 200, angle: 200, speed: 7.0, rate: 2 }],
  flag: { x: 880, y: 184 },
  hint: "提示文字",
}
```

- 世界坐标 **960×512**（30×16 格 × 32 px）
- `emitters`：`x/y` 喷口位置，`angle` 角度（度，0 = 向右，180 = 向左），`speed` 初速，`rate` 每几帧生成一颗
- `flag`：终点坐标，碰上去过关

---

## Roadmap

- [ ] 真正的 bloom（亮部抽样 + blur 叠加）
- [ ] 水面倒影（地面瓷砖上叠模糊水体镜像）
- [ ] 解冻时水流冲开角色的物理反馈
- [ ] 关卡编辑器（拖拽生成 `tiles` 字符串）

---

## License

MIT — 见 [LICENSE](LICENSE)。

灵感来自微信视频号上的一条 Demo 视频（@大橘Pocket，2026-11-24）；本仓库是**独立实现**，未使用原视频任何素材。
