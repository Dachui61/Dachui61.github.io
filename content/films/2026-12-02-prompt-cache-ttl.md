---
slug: "2026-12-02-prompt-cache-ttl"
title: "提示缓存（prompt caching）的 5 分钟存活时钟，如何让 AI 编程账单里多出 23.1% —— 一个「倒计时」机制的科普解读"
date: "2026-12-01"
oneLiner: "一条由 token 组成的长带，前面是绿色的「命中」段，后面是红色的「按原价重算」段；带子尽头挂着一个 5 分钟的沙漏，沙漏漏完，整条带子从绿色变成红色。"
seconds: 125.26
resolution: "1920x1080"
fps: 30
audience: "依据推断 —— 面向会用 AI 编程工具的开发者与科技从业者，发布于 B 站 / 视频号的「每日热点科普」系列（与前 9 期同一受众）"
basis: "用户未提供口播稿与素材；内容全部来自 `research/` 的调研（Requesty 2026-12-01 实测文章、Requesty 2026-11-01 机制文章、Anthropic 官方 Claude Code 缓存文档、Hacker News 讨论）。所有上屏数字来自 `research/facts.md`，每个数字可回指来源。"
brand: "主色 #4FD1C5（缓存命中），强调色 #F2B15C（计时器 / TTL），警报色 #E8706E（未命中 / 重写），对照蓝 #7FA9E8（GPT）；底 #0E1620。字体 Noto Sans SC / Space Grotesk / JetBrains Mono（自托管在 fonts/，SIL OFL 1.1）"
style: "无人值守，由代理自选。选定方向见下方 style 一栏与 `qa/style-frames.png`，理由见文末「本期无人值守决策记录」。"
video: "https://github.com/Dachui61/daily-hot-video/releases/download/2026-12-02-prompt-cache-ttl/2026-12-02-prompt-cache-ttl.mp4"
poster: "/media/films/2026-12-02-prompt-cache-ttl-poster.webp"
---
## 这一期在讲什么

一条由 token 组成的长带，前面是绿色的「命中」段，后面是红色的「按原价重算」段；带子尽头挂着一个 5 分钟的沙漏，沙漏漏完，整条带子从绿色变成红色。

## 口播稿

> 时间轴由 `ffprobe` 对真实配音逐段实测，不是按字数估算。点时间戳跳到视频对应位置。

- [`00:00`](/films/2026-12-02-prompt-cache-ttl/#t=0) — 30 天真实流量统计：Claude 编程账单里 23.1% 花在重建过期的提示缓存上。浪费的不是用量，是你离开的那 5 分钟。
- [`00:12`](/films/2026-12-02-prompt-cache-ttl/#t=12.016) — 先说提示缓存 prompt caching：模型不必把系统提示、工具定义、整段历史每轮重读一遍。
- [`00:19`](/films/2026-12-02-prompt-cache-ttl/#t=19.725) — 原理是逐 token 比对：开头相同才复用，从第一个不一样的 token 起全按原价重算。系统提示里放个时间戳，缓存就废了。
- [`00:29`](/films/2026-12-02-prompt-cache-ttl/#t=29.42) — 计价三档：原样输入 1 倍，写入缓存 1.25 倍，读出只要 0.05 倍。写一次多付 25%，之后每次读省 95%。
- [`00:42`](/films/2026-12-02-prompt-cache-ttl/#t=42.179) — 关键是缓存有时钟，叫 TTL，存活时间。Anthropic 默认只留 5 分钟，每读一次就重置计时器；订阅版 Claude Code 主对话默认走 1 小时。
- [`00:54`](/films/2026-12-02-prompt-cache-ttl/#t=54.079) — 走开 8 分钟回来，整段前缀要按 1.25 倍重写：同一份数据，0.04 美元的读变成 1.05 美元的写。
- [`01:03`](/films/2026-12-02-prompt-cache-ttl/#t=63.309) — 实测像悬崖：Claude 第 5 分钟内完整命中率 98.4%，5 分 15 秒后只剩 6.5%；GPT 的时钟是 30 分钟，撑到 96%。
- [`01:14`](/films/2026-12-02-prompt-cache-ttl/#t=74.594) — 最贵的不是下班回家，而是只休息 5 到 10 分钟：吃掉 8% 的账单，比所有超一小时的加起来还多。同样 30 天实测，GPT 只损失 9.3%。
- [`01:27`](/films/2026-12-02-prompt-cache-ttl/#t=87.272) — 长休息反而不是问题：超过 30 分钟，两边缓存都没了，Claude 损失 7.8%，GPT 8.5%，几乎一样。
- [`01:36`](/films/2026-12-02-prompt-cache-ttl/#t=96.34) — 同价位模型差距更刺眼：一次 5 到 30 分钟的停顿，Sonnet 5.5 花 0.28 美元，GPT-6.1 Sol 只要 0.008 美元，差 34 倍。
- [`01:48`](/films/2026-12-02-prompt-cache-ttl/#t=108.786) — 解法：每隔四分半发一个空请求续上计时器，省 8% 到 9%；或换一小时缓存，写入价翻倍，87% 的会话反而更贵。
- [`01:59`](/films/2026-12-02-prompt-cache-ttl/#t=119.676) — 记住：缓存不是仓库，是会过期的倒计时。决定账单的是你离开多久。

### 来源清单
| # | 标题 | 发布方 | 日期 | URL | 快照 | 用途 |
|---|---|---|---|---|---|---|
| S1 | Claude's 5-minute timer is 23% of your coding bill | Requesty（Daniel Van den Berghe） | 2026-12-01 | https://www.requesty.ai/blog/claude-5-minute-prompt-cache | `snapshots/requesty-claude-5min-timer.html` | 主数据源：30 天真实流量统计、命中率断崖、按休息时长分档的账单损失、单次停顿成本、修复方案与实测 |
| S2 | What is prompt caching? How it works on Claude, GPT and Gemini | Requesty（Daniel Van den Berghe） | 2026-11-01 | https://www.requesty.ai/blog/what-is-prompt-caching | `snapshots/requesty-what-is-prompt-caching.html` | 机制层：KV 缓存 / 前缀逐 token 匹配、`cache_control` 断点、Anthropic 计价倍率表与盈亏平衡点 |
| S3 | How Claude Code uses prompt caching | Anthropic（官方文档） | 页面持续更新，采集于 2026-12-02 | https://code.claude.com/docs/en/prompt-caching | `snapshots/anthropic-claude-code-prompt-caching.md` | 官方口径：两种 TTL（5 分钟 / 1 小时）、1 小时写入价格更高、每次读取刷新计时器、`cache_creation_input_tokens` / `cache_read_input_tokens` 字段含义、按计费方式划分 TTL 桶 |
| S4 | Hacker News 讨论：Claude's 5-minute timer is 23% of your coding bill | Hacker News（社区讨论） | 2026-12-01 | https://news.ycombinator.com/item?id=50717029 | `snapshots/hn-thread-50717029.json` | 第三方讨论与限定条件：社区指出该结论针对 API 流量而非订阅制 Claude Code、提到编译/跑测试超过 5 分钟也会踩坑、缓存保温（cache warming）做法 |
## 来源独立性说明
## 重要限定（必须随片说明）
## 授权

## 制作说明

- 规格：125.26 秒（口播实测，尾部留 1.24 秒呼吸 → 成片 126.5 秒，≤130 秒硬上限）· 横屏 16:9 · 1920×1080 · 30 fps
- 受众 / 平台：依据推断 —— 面向会用 AI 编程工具的开发者与科技从业者，发布于 B 站 / 视频号的「每日热点科普」系列（与前 9 期同一受众）
- 风格：无人值守，由代理自选。选定方向见下方 style 一栏与 `qa/style-frames.png`，理由见文末「本期无人值守决策记录」。
- 品牌：主色 #4FD1C5（缓存命中），强调色 #F2B15C（计时器 / TTL），警报色 #E8706E（未命中 / 重写），对照蓝 #7FA9E8（GPT）；底 #0E1620。字体 Noto Sans SC / Space Grotesk / JetBrains Mono（自托管在 fonts/，SIL OFL 1.1）
- 内容依据：用户未提供口播稿与素材；内容全部来自 `research/` 的调研（Requesty 2026-12-01 实测文章、Requesty 2026-11-01 机制文章、Anthropic 官方 Claude Code 缓存文档、Hacker News 讨论）。所有上屏数字来自 `research/facts.md`，每个数字可回指来源。

