---
slug: "2026-11-27-linux-vms-in-browser-tab"
title: "Hacker News 上 `michidk/sidebyside` 的 \"Three Linux VMs in a browser tab, each running a different browser\" —— 一个纯静态网页，在同一个浏览器标签页里并排跑 Firefox / Chromium / Epiphany 三个真实桌面浏览器，每个跑在自己的一台 Linux 虚拟机里，虚拟机用 WebAssembly 跑在你这台机器的浏览器里"
date: "2026-11-27"
episode: 6
oneLiner: "「不是把程序缩小，是把整台操作系统编译进去」；画面记忆点 = 那个带四个角括号的圆角容器，从一个标签页的边框，一路长成嵌套的宿主浏览器 ⊃ Linux 内核 ⊃ 用户态三层结构。"
seconds: 127.8
resolution: "1920x1080"
fps: 30
audience: "据 hot 数据源（百度热搜 / 今日头条 / 哔哩哔哩 / Hacker News / Wikipedia Trending）推断，目标是中文信息流里对科技话题有兴趣的普通观众，因此术语首次出现给英文原文，不做前置知识假设。"
basis: "全部来自当天调研的一手来源（`research/sources.md` 7 个来源、`research/facts.md` 18 条可上屏事实）。口播稿由代理撰写并由 AI 合成语音；BGM 与音效由内置合成器生成。"
brand: "无品牌方。主色 #5FD3C4，强调色 #F2BB68，字体 Noto Sans SC / JetBrains Mono（在 `fonts/`）。"
style: "由代理自选 `concept-morph`（默认风格，科普题材适配度最高），并按 Runbook §0「无人值守授权」把该方向的静帧渲进 `qa/style-frames.png`。理由见「本期无人值守决策记录」。"
video: "https://github.com/Dachui61/daily-hot-video/releases/download/2026-11-27-linux-vms-in-browser-tab/2026-11-27-linux-vms-in-browser-tab.mp4"
poster: "/media/films/2026-11-27-linux-vms-in-browser-tab-poster.webp"
---
## 这一期在讲什么

「不是把程序缩小，是把整台操作系统编译进去」；画面记忆点 = 那个带四个角括号的圆角容器，从一个标签页的边框，一路长成嵌套的宿主浏览器 ⊃ Linux 内核 ⊃ 用户态三层结构。

## 口播稿

> 时间轴由 `ffprobe` 对真实配音逐段实测，不是按字数估算。点时间戳跳到视频对应位置。

- [`00:00`](/films/2026-11-27-linux-vms-in-browser-tab/#t=0.5) — 11月25日，一个网页冲上了Hacker News。点开它，同一个标签页里，三台Linux电脑同时启动，每台跑着不同的浏览器。不是截图，是真的。
- [`00:13`](/films/2026-11-27-linux-vms-in-browser-tab/#t=13.75) — Firefox、Chromium、Epiphany是三个完全不同的引擎。想同时打开同一个网址对比差别，通常得准备三台机器。
- [`00:24`](/films/2026-11-27-linux-vms-in-browser-tab/#t=24.608) — 这个项目叫Side by Side，做法是把Linux内核整个编译成WebAssembly。内核不是模拟出来的，是真的编译成wasm模块，跑在你的浏览器里。
- [`00:37`](/films/2026-11-27-linux-vms-in-browser-tab/#t=37.857) — 只有一件事被模拟：用户态。浏览器是aarch64二进制，由叫kwemu的模拟器跑——它用Zig写成，直接链接进内核，走内核自己的页表。
- [`00:51`](/films/2026-11-27-linux-vms-in-browser-tab/#t=51.92) — Firefox发起系统调用时，不是撞进模拟的墙，而是直接回到内核，由原生wasm处理，中间没有模拟陷阱。
- [`01:01`](/films/2026-11-27-linux-vms-in-browser-tab/#t=61.117) — 屏幕从哪来？浏览器用Wayland画界面，wland把合成器也编译成wasm，只有六十五KB。客户机里的中继保留文件描述符，其余走vsock传回网页。
- [`01:15`](/films/2026-11-27-linux-vms-in-browser-tab/#t=75.354) — 网络更绕：浏览器开不了裸socket，客户机的TCP先走WebSocket，绕到公共的Wisp中继再出去。代价是中继看得见你连了哪些主机。
- [`01:29`](/films/2026-11-27-linux-vms-in-browser-tab/#t=89.033) — 代价还有：首次打开要一到三分钟，下载约八百兆；没有GPU只能软件渲染。网站能看到navigator.webdriver等于true，藏不住。
- [`01:42`](/films/2026-11-27-linux-vms-in-browser-tab/#t=102.41) — HN上还有人质疑隔离：宿主浏览器本身内存不安全，客户机里仍可能链式逃逸。这是评论者观点，不是定论。
- [`01:54`](/films/2026-11-27-linux-vms-in-browser-tab/#t=114.162) — 记住一句：让浏览器跑进浏览器，关键不是把程序缩小，而是把整台操作系统编译进去。同一天还有tabc，把容器也塞进了标签页。

### 来源清单
## S1 · 主项目：Side by Side（本次热点条目本体）
## S2 · 主项目代码仓库
## S3 · 虚拟机内核：unkernel
## S4 · 图形栈：wland（Wayland 合成器）
## S5 · 网络出口：Wisp 协议
## S6 · 同类项目：tabc（对照参考）
## S7 · HN 讨论中的质疑（用于"现实影响"一节）
## 来源状态说明

## 制作说明

- 规格：127.8 秒（= 3834 帧 @ 30fps；口播实测 127.755 s，尾部留 0.045 s 给落版，不截断、不变速）· 横屏 16:9 · 1920×1080 · 30 fps
- 受众 / 平台：据 hot 数据源（百度热搜 / 今日头条 / 哔哩哔哩 / Hacker News / Wikipedia Trending）推断，目标是中文信息流里对科技话题有兴趣的普通观众，因此术语首次出现给英文原文，不做前置知识假设。
- 风格：由代理自选 `concept-morph`（默认风格，科普题材适配度最高），并按 Runbook §0「无人值守授权」把该方向的静帧渲进 `qa/style-frames.png`。理由见「本期无人值守决策记录」。
- 品牌：无品牌方。主色 #5FD3C4，强调色 #F2BB68，字体 Noto Sans SC / JetBrains Mono（在 `fonts/`）。
- 内容依据：全部来自当天调研的一手来源（`research/sources.md` 7 个来源、`research/facts.md` 18 条可上屏事实）。口播稿由代理撰写并由 AI 合成语音；BGM 与音效由内置合成器生成。

