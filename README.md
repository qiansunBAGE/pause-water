# PAUSE — 冻水跳

> 按一下 **Shift** 冻结空中的水流，踩着冻住的水滴往上跳。
> 一个把「时间停止」做成核心玩法的平台跳跃游戏，**PC 键盘 / 手机触屏双端**。

**简体中文** ｜ [English](README.en.md)

### ▶ [点这里直接在线玩](https://qiansunbage.github.io/pause-water/)

![MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![no dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![single file](https://img.shields.io/badge/single--file-39KB-yellow.svg)
![levels](https://img.shields.io/badge/levels-7-orange.svg)
![mobile](https://img.shields.io/badge/mobile-touch%20ready-success.svg)

![冻结状态](docs/frozen.png)
![触屏界面](docs/touch.png)

单文件、零依赖、零构建、零网络请求。**双击 `index.html` 就能玩**，手机浏览器打开也一样。

---

## 目录

- [这是什么](#这是什么)
- [玩法](#玩法)
- [双端操作](#双端操作)
- [关卡](#关卡)
- [核心机制：水合并渲染](#核心机制水合并渲染metaball)
- [冻结即碰撞体](#冻结即碰撞体)
- [v4.0 新增](#v40-新增)
- [手感参数](#手感参数)
- [快速开始](#快速开始)
- [调参](#调参)
- [自己加关卡](#自己加关卡)
- [Roadmap](#roadmap)
- [License](#license)

---

## 这是什么

一个横版平台游戏，但地形不是画出来的，是**水**：

- 喷口持续喷出弧形水柱，水滴按抛物线飞、落地炸成水花并留下短暂湿痕
- 按一下 **Shift**（触屏点右下角），空中所有水滴**瞬间定格**，每颗变成**实体平台**
- 踩着冻住的水滴往上跳，够到红旗过关
- 再按一下解冻，水继续流，站在上面的你会掉下去

整个游戏 **39 KB** 一个 HTML 文件，没有 npm、没有打包器、没有外部图片或音频。画面全由代码现算，音效由 WebAudio 现场合成。

---

## 玩法

| 键 | 作用 |
|---|---|
| `A` `D` / `←` `→` | 移动 |
| `空格` `W` `↑` | 跳（按住跳得高，松开变短跳） |
| **`Shift`** / `J` / `K` | **按一下冻结，再按一下解除** |
| `R` | 重玩本关 |
| `M` | 重新选择操作方式（键盘 / 触屏） |
| `F` | 显示帧率与实体数 |

- 冻结**没有冷却、没有能量限制**，想冻多久冻多久
- 左上角胶囊显示 **FLOWING** / **FROZEN**
- 右上角是关卡进度 `x / 7`

---

## 双端操作

**启动时先选操作方式**，选择会记在 `localStorage`，下次直接进：

| 选择 | 操作 |
|---|---|
| ⌨ **键盘** | A/D 移动、空格跳、Shift 冻结 |
| 👆 **触屏** | 左下 `←` `→` 移动，右下 `↑` 跳跃 + 上方的「冻结」大钮 |

左右手分工：左手推方向，右手管跳和冻结。触屏按钮是**多点触控**的，可以按住方向的同时点冻结，互不冲突。手机竖屏会提示横过来玩（横版游戏竖屏太小）。

---

## 关卡

| # | 名字 | 考点 |
|---|---|---|
| 1 | 第一滴 | 认识机制，单喷口 |
| 2 | 阶梯 | 用第二股水流垫脚 |
| 3 | 逆流 | 等水流到合适高度再冻 |
| 4 | 双流 | 两股水在空中交叉，选冻哪一段 |
| 5 | 长跳 | 跨度超远，必须踩着水过去 |
| 6 | 竖井 | 向上喷的水柱冻住就是梯子 |
| 7 | 终点 | 三喷口综合关 |

通关后有结算，全部通过显示「全部通关」并回到第一关。

---

## 核心机制：水合并渲染（metaball）

水不是一颗颗分开的圆，而是**一整块连续流体**。每颗水滴画成一张「径向 alpha 势场」，再用合成模式叠加：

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

// 3) 球形高光（source-atop 不溢出轮廓）
ctx.globalCompositeOperation = "source-atop";
```

`lighter` 让相邻势场的 alpha **相加饱和**：重叠处变成实心、自然桥接成连续水流，只有场强不足的地方才断开成独立水珠——这正是 metaball 的数学行为，但全部交给合成器，边缘天然平滑，**零锯齿、零 CPU 循环**。

### 走过的弯路

第一版是 1/4 分辨率 `ImageData` 逐像素算场（`f = Σ r²/d²` 后阈值化），两个致命问题：

1. 4 px 量化 → 边缘呈**齿轮状锯齿**，`imageSmoothing` 救不回来
2. 30 颗水滴 × 3 万像素 = **30 万次平方距离**，每帧还要 `putImageData` 回读

换成 GPU 合成方案后实测 **60 fps**（960×512），CPU 占用几乎为零。

---

## 冻结即碰撞体

冻结瞬间把每颗水滴**转成 AABB** 塞进 `solids` 数组，直接复用瓦片碰撞代码：

```js
for (const d of drops) {
  const s = d.r * 1.15;
  solids.push({ x: d.x - s, y: d.y - s, w: s*2, h: s*2, drop: d });
}
```

解冻时移除；如果角色卡在冻结块里，向上顶出来。碰撞盒边长取 `r × 1.15`，与融合后的视觉尺寸对齐，不会出现「看着没踩到却站住」。

---

## v4.0 新增

| 能力 | 说明 |
|---|---|
| **双端支持** | 启动选键盘 / 触屏，触屏有虚拟按键，多点触控 |
| **7 关** | 从 3 关扩到 7 关，每关一个新考点 |
| **真 bloom** | 半分辨率亮部缓冲 + blur，用 `lighter` 叠回水柱 |
| **落地湿痕** | 水滴炸开在地面留 1.5 秒反光斑 |
| **解冻推挤** | 解冻时挤在身上的水会把角色推开、往上顶 |
| **通关结算** | 过关 / 全部通关画面，2 秒自动进下一关 |
| **竖屏提示** | 手机竖屏提醒横过来玩 |

---

## 手感参数

```js
const GRAV = 0.84;             // 重力
player.vy = -13.6;             // 跳跃初速度
const acc = 1.1, maxv = 4.3;   // 加速度 / 最大速度
```

三个细节让跳小水珠不挫败：**8 帧跳跃缓冲**、**7 帧土狼时间**、**可变跳高**。

---

## 快速开始

```bash
# 方式 1：双击 index.html

# 方式 2：本地静态服务
python -m http.server 8000
# 打开 http://localhost:8000
```

手机测试：电脑起服务后，同一 WiFi 下用手机访问 `http://<电脑IP>:8000`。

---

## 调参

| 参数 | 作用 |
|---|---|
| `const FIELD = 1.80;` | 势场半径系数，**越大水越粘**（1.3 断开成珠，2.2 糊成一团） |
| `const CORE = 0.56;` | 核心实心区占比 |
| `const GRAV = 0.84;` | 重力 |
| `player.vy = -13.6;` | 跳跃初速度 |
| `const acc = 1.1, maxv = 4.3;` | 加速度 / 最大速度 |
| `const s = d.r * 1.15;` | 冻结水珠碰撞盒系数（越大越好踩） |
| `const DROP_GRAV = 0.32;` | 水滴下坠加速度 |
| 喷口 `rate` | 生成间隔，越小越密 |
| CSS `--u` | 所有 UI 尺寸单位（= 画布宽 / 100），改一处全跟着变 |

---

## 自己加关卡

`LEVELS` 是数组，每项一关：

```js
{
  name: "8 — 你的关", subtitle: "Your Level",
  tiles: [ /* 16 行，每行 30 字符；'#' 实心 */ ],
  emitters: [{ x: 600, y: 200, angle: 200, speed: 7.0, rate: 2 }],
  flag: { x: 880, y: 184 },
  hint: "提示文字",
}
```

- 世界坐标 **960×512**（30×16 格 × 32 px）
- `emitters`：`x/y` 喷口，`angle` 角度（0=右，180=左，270=上），`speed` 初速，`rate` 每几帧一颗
- `flag`：终点。**旗子高度要落在玩家站得住的高度**（平台顶 − 19 左右），否则够不到

---

## Roadmap

- [x] 真 bloom
- [x] 落地湿痕
- [x] 解冻物理反馈
- [x] 移动端触屏
- [ ] 关卡编辑器（拖拽生成 `tiles`）
- [ ] 计时与最少冻结次数排行
- [ ] 音效可开关 / 完整 BGM

---

## License

MIT — 见 [LICENSE](LICENSE)。

灵感来自微信视频号上的一条 Demo 视频（@大橘Pocket，2026-11-24）；本仓库是**独立实现**，未使用原视频任何素材。
