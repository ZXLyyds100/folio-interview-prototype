# Folio — Interview Archive Prototype

> **A tactile macOS Liquid Glass interactive prototype for organizing technical interviews — crafted with A2A physical still-life aesthetics, Apple HIG craft, and Codex-grade minimalist typography.**
>
> 一个面向技术面试沉淀的交互式设计原型：融合 **macOS Liquid Glass** 桌面范式、**A2A（Article-to-Art）物理静物写实质感** 与 **Codex / Apple Notes 极简开放画布**，单文件零依赖即可直接在浏览器体验。

[**Live Interactive Demo (GitHub Pages)**](https://zxlyyds100.github.io/folio-interview-prototype/) · [**Browse Single-File Prototype (`index.html`)**](./index.html)

![Folio Living Ink — WebGL2 3D-Relief Marbled Fluid & Dark Liquid Glass](docs/screenshots/00-living-ink-notes.png)

---

## 项目简介 · Overview

求职与技术面试往往跨越多家公司、多个轮次（一面 / 二面 / 三面 / HR / Offer），面经、岗位链接（JD）、追问薄弱点与下一轮准备事项散落在各处。

**Folio** 是一个以**设计表达与交互体验**为核心的高保真单文件 HTML 原型，覆盖面试全周期的整理闭环：

1. **面试档案与 Markdown 笔记 (`Interview Notes`)**：记录公司、岗位、JD 链接（支持跳转/复制/行内编辑）、多轮次面经与问答；内置完整 Markdown 渲染引擎（标题、加粗、行内代码、语法高亮代码块+一键复制、表格、引用、任务清单），支持 `Read / Edit / Source` 三态切换。
2. **进展与时间轴总览 (`Timeline & Pipeline`)**：一目了然查看各公司当前所处轮次与全量按时间倒序排列的面试记录，点击任意条目直达对应轮次笔记。
3. **AI 快速归纳工作台 (`AI Distillation Studio`)**：粘贴原始面试流水账/口述记录（或一键载入预设样例），按 `Full Brief / Q&A Only / Gaps Only` 提炼为结构化 Markdown 问答、薄弱点与下一轮准备项，并一键写入指定面试轮次。
4. **面后复盘与准备清单 (`Post-Interview Review`)**：跨公司聚合所有标记待完善的薄弱问题，支持主题筛选、行内直接润色标准答案、标记已掌握，以及 Apple Reminders 风格的下一轮待办清单、全量 Markdown 导出与 Demo 重置。

---

## 设计理念 · Design Philosophy

本原型在迭代过程中刻意剔除了常见的“AI 生成 SaaS 模板感”（例如卡片套卡片、字母方块头像、粗色条、彩色胶囊标签堆砌），围绕三个核心原则重构所有组件：

### 1. A2A 写实物理微质感（Physical Still-Life Craft）

直接呼应背景静物摄影中的**玄武岩原石、磨砂玻璃板、张紧陶土细线与拉丝黄铜**材质：

![Bespoke Physical macOS Dock Icons](docs/screenshots/07-dock-closeup.png)

- **写实微缩物理 Dock 图标**：底部 macOS 液态玻璃 Dock 放置 5 个独立材质的写实图标——亚麻布面精装本与陶土丝带书签（Notes）、拉丝黄铜表圈弧面玻璃罗盘（Timeline）、暗调光学折射棱镜（AI Distill）、叠层磨砂玻璃与玄武岩原石（Review）、切削阳极氧化铝 `+` 键帽（New），右侧紧接 6 张无边框写实静物壁纸缩略图，均带有原生波浪放大动效。
- **可拖拽 3D 光学玻璃游标滑块（Draggable Optical Vernier Loupe）**：精细雕磨的铣削凹槽轨道、内置光泽矿石导丝、双层游标精密刻度、垂直立面玄武岩刻度钉，以及**带左右微雕滚花防滑纹与顶部三角准线的 3D 弧面磨砂玻璃游标**——支持鼠标/触控 60fps 顺滑拖拽实时跟随、浮窗阶段读数与松手磁吸落位（同时支持点击标尺与键盘方向键微调）。

![Draggable 3D Frosted-Glass Optical Loupe](docs/screenshots/08-optical-slider.png)

### 2. 中英文双语切换（默认中文）与 Codex / Apple 极简画布

- **顶部 macOS 风格 `中 / EN` 实时切换（默认中文，快捷键 `L`）**：覆盖全部界面文案、日期时钟、进度阶段、AI 提炼规则与内置演示面经（自动保留用户自定义编辑内容）。
- 取消无意义的嵌套边框卡片与 `[A]/[S]` 字母方块，依靠 `0.5px` 极细分割线、等宽序号（`01`、`02`）、清晰字重层级与留白构建阅读秩序。
- 所有切换器采用原生 **macOS 凹槽分段控制器（Segmented Control）** 与独立 Portal 挂载的毛玻璃下拉菜单，避免原生 `<select>` 割裂感与容器裁切。

### 3. WebGL2 实时 3D 浮雕墨韵流体引擎（Inkora-Inspired Fluid Ink）

内置完整 9 着色器 **WebGL2 Navier-Stokes 不可压缩流体求解器**（`RGBA16F` 乒乓帧缓冲 + 20 步 Jacobi 压力投影 + 涡量约束 + 空间梯度 3D 浮雕法线光照 + 胶片微粒防色带）：

![Living Ink Full-Bleed WebGL2 Marbled Fluid Desktop](docs/screenshots/00-living-ink-desktop.png)

- **专属 `墨韵流体 · Living Ink` 暗夜底图**：青瓷绿（`#63C4A8`）、宣纸象牙白（`#EFE9DC`）、印泥朱砂红（`#E2533A`）与琥珀金（`#E3A857`）在深邃玄黑背景中交织卷曲成 3D 大理石纹墨韵，穿透悬浮的 macOS 液态玻璃窗口形成实时折射光晕。
- **全底图自适应与实时交互**：支持在全部 6 张明/暗 A2A 静物底图上自适应切换水墨矿石质感（明调透明水墨浮雕 / 暗调发光流墨）；移动鼠标随处搅动墨水，在桌面**拖动**可绘制旋涡墨带，点击底栏**「滴一滴墨」** / 右键 / `Space` 可触发六向散射墨花；顶部波浪图标（快捷键 `I`）随时开关流体引擎。
- **仿 macOS 桌面双向交互**：点击窗口外桌面空白处，窗口沿对应 Dock 图标方向动态缩放收起（Genie 动效）；**再次点击桌面任意位置**或任意 Dock 图标即刻平滑弹回。

---

## 界面展示 · Visual Walkthrough

### Timeline & Pipeline — 游标光学进度与极简时间轴

**明调液态玻璃（Stones & Frosted Glass）**

![Timeline & Pipeline — Light](docs/screenshots/02-timeline-light.png)

**暗调液态玻璃（Dark Slate Studio）**

![Timeline & Pipeline — Dark](docs/screenshots/03-timeline-dark.png)

---

### AI Distillation Studio — 无缝双栏提炼工作台

左右无边框 `0.5px` 中缝分屏，左侧直接输入原始面经或加载预设样例，右侧实时预览结构化 Markdown 与语法高亮代码块，并支持一键提交到目标轮次与复盘队列。

![AI Distillation Studio](docs/screenshots/04-ai-studio.png)

---

### Post-Interview Review — 薄弱项复盘与面后清单

左侧聚合所有待打磨的面试薄弱题（行内聚焦即编辑、回车保存），右侧为 Apple Reminders 风格的圆形勾选待办清单与 Markdown 全量导出入口。

![Post-Interview Review — Dark](docs/screenshots/05-review-dark.png)

---

### Interactive macOS Desktop — 点击壁纸收起 / 再次点击返回

点击桌面空白处即可收起窗口欣赏背景静物摄影，再次点击桌面或底部 Dock 图标即可动态恢复窗口。

![Minimized macOS Desktop](docs/screenshots/06-desktop-minimized.png)

---

## 交互与快捷键 · Interactions & Shortcuts

| 操作 / 快捷键 | 说明 |
| --- | --- |
| **移动 / 拖动桌面背景** | 实时搅动 WebGL2 3D 浮雕墨水流体；拖动桌面可绘制旋涡而不误触收起窗口 |
| **右键桌面 / `Space` / 滴一滴墨** | 在画布上触发六向散射墨花爆发 |
| **顶部波浪图标 / `I`** | 开启或暂停实时墨韵流体引擎 |
| **拖动 3D 光学玻璃游标** | 顺滑拖拽实时切换面试进展阶段（松手自动磁吸落位，支持方向键微调） |
| **顶部 `中 / EN` 切换 / `L`** | 中英文双语一键切换（默认中文） |
| **点击桌面空白处** | 动态收起窗口至 Dock；**再次点击桌面任意位置**恢复窗口 |
| **点击底部 Dock 图标** | 切换视图；若点击当前已激活视图则收起/恢复窗口 |
| `1` / `2` / `3` / `4` | 快速切换 `Notes` / `Timeline` / `Distill` / `Review` |
| `N` | 打开新建面试记录弹窗 |
| `M` | 最小化 / 恢复当前窗口 |
| `[` / `]` | 上一张 / 下一张 A2A 静物壁纸 |
| **顶部水滴图标** | 切换 `Clear`（通透液态玻璃）/ `Frosted`（高磨砂玻璃）材质 |
| **红 / 黄 / 绿交通灯** | 隐藏至 Dock / 最小化至 Dock / 展开与还原窗口尺寸 |

---

## 项目结构与本地运行 · Structure & Usage

```text
folio-interview-prototype/
├── index.html                  # 单文件完整原型（纯原生 CSS/JS + 6 张内嵌 Base64 壁纸，零构建、零外链 CDN）
├── docs/
│   └── screenshots/            # 实机渲染高清截图（明/暗模式、各视图与 Dock 细节）
├── LICENSE                     # MIT License & 第三方静物素材署名
└── README.md
```

### 本地直接体验

无需安装依赖或启动构建工具，直接用浏览器打开即可（数据自动持久化至 `localStorage`）：

```bash
git clone https://github.com/ZXLyyds100/folio-interview-prototype.git
cd folio-interview-prototype
open index.html
```

---

## 致谢与协议 · Credits & License

- 本项目以 [MIT License](./LICENSE) 开源。
- 视觉艺术方向参考 [`stlin256/article-to-art`](https://github.com/stlin256/article-to-art)（A2A 编辑艺术风格指南），其中 3 张静物壁纸（`Crystal Dome`、`Glass Prism & Cobalt`、`Paper Trajectories`）复用自该仓库的 MIT 开源示例素材，其余 3 张（`Stones & Frosted Glass`、`Vellum Strata`、`Dark Slate Studio`）为原创生成静物插画。
