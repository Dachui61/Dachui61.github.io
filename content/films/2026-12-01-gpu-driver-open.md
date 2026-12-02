---
slug: "2026-12-01-gpu-driver-open"
title: "2026-11-30  Hacker News 热门的「用 Rust 重写英伟达 Linux 驱动」项目（nvdriver）作为引子，科普「GPU 驱动分层\"与驱动作为守门人的机制\""
date: "2026-12-01"
episode: 2
oneLiner: "GPU 的上限，一半在硅片里，一半在驱动里 —— 五层栈压成一根两段的条，左半琥珀（硅片）、右半青蓝（驱动）。"
seconds: 120.4
resolution: "1920x1080"
fps: 30
audience: "中文泛科技观众（B 站 / 视频号横屏科普）。依据：Runbook §0 已确认「16:9 横屏 1920×1080 / 30 fps」「中文解说 + 中文字幕」。"
basis: "资料见 `research/sources.md`（8 个独立来源：NVIDIA 官方 README ×2、CUDA 官方文档、Mesa 官方文档、Nouveau 官方 wiki、Rust for Linux 官方站点、GitHub 项目仓库与文档、Hacker News 讨论帖）与 `research/facts.md`（16 条可上屏事实，每条可回指来源，并逐条标注「确定事实 / 项目自述 / 不上屏」）。口播稿由代理撰写（见下方来源声明）。BGM 与音效由 AI 代码合成（`score.mjs` / `score.sfx.mjs`）。"
brand: "主色 `#57C8E0`（软件 / 驱动 / 命令），强调色 `#F2B15C`（硬件 / 硅片 / 数值），语义红 `#E8706E`（被锁 / 争议，始终配文字标记）；字体 Noto Sans SC（中文）+ Space Grotesk（数字）+ JetBrains Mono（代码），文件在 `fonts/`。"
style: "本项由代理自主决策（无人值守授权）。选定方向：`concept-morph`（概念形变），理由见「本期无人值守决策记录」。风格帧存 `qa/style-frames.png`。"
video: "https://github.com/Dachui61/daily-hot-video/releases/download/2026-12-01-gpu-driver-open/2026-12-01-gpu-driver-open.mp4"
poster: "/media/films/2026-12-01-gpu-driver-open-poster.webp"
---
## 这一期在讲什么

GPU 的上限，一半在硅片里，一半在驱动里 —— 五层栈压成一根两段的条，左半琥珀（硅片）、右半青蓝（驱动）。

## 口播稿

> 时间轴由 `ffprobe` 对真实配音逐段实测，不是按字数估算。点时间戳跳到视频对应位置。

- [`00:00`](/films/2026-12-01-gpu-driver-open/#t=0) — 有开发者报告：同一代芯片，专业计算卡之间能直接互传数据；消费级显卡之间，同样的活儿却得绕道主机内存过。差的不在芯片，而在驱动。
- [`00:15`](/films/2026-12-01-gpu-driver-open/#t=15.951) — 程序到底是怎么指挥GPU的？中间隔着几层？把这栈东西拆开，你就知道卡住你的常常不是硬件。
- [`00:24`](/films/2026-12-01-gpu-driver-open/#t=24.217) — 第一层是你的代码，调用CUDA；下一层是Linux内核里的驱动模块；再往下是跑在GPU上的GSP固件；最底下才是硅片。每一层都握着一点权限。
- [`00:37`](/films/2026-12-01-gpu-driver-open/#t=37.551) — 关键在驱动这一层。它不只是翻译命令，还像一道闸门：先给显卡贴上品牌标签，再查一块PCIe交换芯片的白名单，才决定放不放行。
- [`00:49`](/films/2026-12-01-gpu-driver-open/#t=49.949) — 一份2026年11月的逆向分析报告称，官方闭源驱动里写死了规则：消费级卡之间关掉直连，显存映射窗口默认只有256兆，老架构被挡在开放模块外面。
- [`01:04`](/films/2026-12-01-gpu-driver-open/#t=64.293) — 那能不能自己写一个？英伟达开放的内核模块，官方说明白：与操作系统无关的核心，仍然只以二进制形式提供，并没有给出源码。
- [`01:14`](/films/2026-12-01-gpu-driver-open/#t=74.257) — 开源这条线也没停过：社区写出了自己的内核驱动，Mesa里的NVK已经是合规的Vulkan 1.4，Rust内核里的Nova也进了主线。只是固件要英伟达签名，部分老卡没法自动调频。
- [`01:29`](/films/2026-12-01-gpu-driver-open/#t=89.643) — 2026年11月27日，有人用Rust重写了这一层，叫nvdriver，不用标准库，直接编进内核。第二天就在技术社区拿到565分、三百多条评论。
- [`01:43`](/films/2026-12-01-gpu-driver-open/#t=103.168) — 但它很新：只有V100在八卡真机上验证过，其他架构还停在离线仿真，社区对这种做法本身也吵得很凶。
- [`01:54`](/films/2026-12-01-gpu-driver-open/#t=114.832) — 记住：GPU的上限，一半在硅片里，一半在驱动里。

### 来源清单
## S1 · 开源仓库 · QuixiAI/nvdriver 的 README（项目一手材料）
## S2 · 同仓库 ·《You Paid for the Silicon. NVIDIA's Driver Locked It Away.》
## S3 · 官方 · NVIDIA Linux Open GPU Kernel Module Source（README）
## S4 · 官方文档 · NVIDIA CUDA Driver API Reference Manual 13.5
## S5 · 官方文档 · Mesa 3D 的 NVK 驱动
## S6 · 官方 wiki · Nouveau（freedesktop.org）
## S7 · 官方站点 · Rust for Linux · Nova GPU Driver
## S8 · 独立来源 · Hacker News 讨论帖（id 50698903）
## S9 · 当日热点榜（选题依据，非事实来源）
## 来源充分性判断

## 制作说明

- 规格：120.4 秒（口播实测 119.604 s，尾部留 0.796 s 呼吸）· 横屏 16:9 · 1920×1080 · 30 fps
- 受众 / 平台：中文泛科技观众（B 站 / 视频号横屏科普）。依据：Runbook §0 已确认「16:9 横屏 1920×1080 / 30 fps」「中文解说 + 中文字幕」。
- 风格：本项由代理自主决策（无人值守授权）。选定方向：`concept-morph`（概念形变），理由见「本期无人值守决策记录」。风格帧存 `qa/style-frames.png`。
- 品牌：主色 `#57C8E0`（软件 / 驱动 / 命令），强调色 `#F2B15C`（硬件 / 硅片 / 数值），语义红 `#E8706E`（被锁 / 争议，始终配文字标记）；字体 Noto Sans SC（中文）+ Space Grotesk（数字）+ JetBrains Mono（代码），文件在 `fonts/`。
- 内容依据：资料见 `research/sources.md`（8 个独立来源：NVIDIA 官方 README ×2、CUDA 官方文档、Mesa 官方文档、Nouveau 官方 wiki、Rust for Linux 官方站点、GitHub 项目仓库与文档、Hacker News 讨论帖）与 `research/facts.md`（16 条可上屏事实，每条可回指来源，并逐条标注「确定事实 / 项目自述 / 不上屏」）。口播稿由代理撰写（见下方来源声明）。BGM 与音效由 AI 代码合成（`score.mjs` / `score.sfx.mjs`）。

