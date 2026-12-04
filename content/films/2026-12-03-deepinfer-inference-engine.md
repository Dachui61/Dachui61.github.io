---
slug: "2026-12-03-deepinfer-inference-engine"
title: "DeepSeek 开源的高性能大模型推理框架 DeepInfer —— 为什么「国产芯片能不能跑大模型」这道题，"
date: "2026-12-03"
oneLiner: "芯片决定你有多强，引擎决定你有多快。"
seconds: 107.1
resolution: "1920x1080"
fps: 30
audience: "关心 AI 基础设施的开发者与科技从业者；发布在个人站 dachui61.github.io（短片栏目）。"
basis: "research/facts.md 的 14 条可上屏事实（全部可回指来源）；github.com/deepseek-ai/DeepInfer"
brand: "无企业品牌要求。主色 #E9A13B（琥珀，推理引擎）；强调色按对象身份分配。"
style: "无人值守，代理自选方向（见下方「本期无人值守决策记录」）。风格帧已渲出并存在"
video: "https://github.com/Dachui61/daily-hot-video/releases/download/2026-12-03-deepinfer-inference-engine/2026-12-03-deepinfer-inference-engine.mp4"
poster: "/media/films/2026-12-03-deepinfer-inference-engine-poster.webp"
---
## 这一期在讲什么

芯片决定你有多强，引擎决定你有多快。

## 口播稿

> 时间轴由 `ffprobe` 对真实配音逐段实测，不是按字数估算。点时间戳跳到视频对应位置。

- [`00:00`](/films/2026-12-03-deepinfer-inference-engine/#t=0) — DeepSeek 开源的 DeepInfer 不是新模型，是把模型运算翻译成芯片指令的翻译机。
- [`00:08`](/films/2026-12-03-deepinfer-inference-engine/#t=8.44) — 先看大模型的三层：权重是知识，芯片是肌肉，中间那层推理引擎决定它跑多快。
- [`00:16`](/films/2026-12-03-deepinfer-inference-engine/#t=16.417) — 英伟达芯片配 CUDA，这套软件栈打磨了近二十年。换卡没有配套引擎，纸面算力再高也变不出速度。
- [`00:25`](/films/2026-12-03-deepinfer-inference-engine/#t=25.159) — 所以开源这套引擎，等于给昇腾 950 这类卡补上了缺的那层软件。
- [`00:31`](/films/2026-12-03-deepinfer-inference-engine/#t=31.463) — DeepInfer 是 DeepSeek 生产服务在用的推理框架，基于 vLLM 构建，也参考 SGLang 和 TensorRT-LLM。
- [`00:41`](/films/2026-12-03-deepinfer-inference-engine/#t=41.866) — 它支持英伟达 SM100 GPU 和华为昇腾 950 NPU，昇腾侧需要 CANN 9.3。
- [`00:49`](/films/2026-12-03-deepinfer-inference-engine/#t=49.412) — 引擎干三件苦活：把模型拆成硬件能吃的算子，把请求排成队列，让权重别来回搬。为此写了一套自研内核。
- [`01:01`](/films/2026-12-03-deepinfer-inference-engine/#t=61.742) — 最难的是混合专家 MoE：每个词只分给少数几个专家，专家分散在不同卡上，一次推理就是几十上百张卡互传数据。
- [`01:12`](/films/2026-12-03-deepinfer-inference-engine/#t=72.493) — 注意力是另一个瓶颈。V4.1-Flash 用 CSA2 稀疏注意力，KV 缓存压到每个 token 890 字节。滑动窗口默认只回放最后 140 个 token。
- [`01:26`](/films/2026-12-03-deepinfer-inference-engine/#t=86.274) — 省算力还有一招：DSpark 先起草几个 token，主模型用置信度决定验不验，草稿长度默认 5 个。
- [`01:34`](/films/2026-12-03-deepinfer-inference-engine/#t=94.668) — 这次还不含 KV 缓存系统、预填充与解码分离、跨副本负载均衡。发动机开源了，整车还得自己装。
- [`01:43`](/films/2026-12-03-deepinfer-inference-engine/#t=103.364) — 记住这一句：芯片决定你有多强，引擎决定你有多快。

### 来源清单
## 1. DeepInfer 官方仓库与 README（第一手来源）
## 2. GitHub REST API 仓库元数据（机器可读）
## 3. DeepSeek V4.1 Flash 推理部署 Q&A（官方文档）
## 4. HuggingFace 模型卡：DeepSeek-V4.1-Flash-1017（DeepInfer 默认 checkpoint）
## 5. HuggingFace 模型卡：DeepSeek-V4.1-Flash（模型本体）
## 6. 雷峰网深度报道（技术机制解读）
## 7. 腾讯新闻 / IT时代网：开源宣布报道
## 8. 七牛云资讯：DeepInfer 指南与概念百科
## 其他已抓取 / 备查来源（补充，不计入上述 8 条）
## 抓取失败 / 未能证实的来源
| 来源 | 状态 | 说明 |
| --- | --- | --- |
| zh.wikipedia.org / en.wikipedia.org（推测解码、MoE、CUDA、昇腾等条目） | **失败** | 本机到 wikipedia 域全部连接超时（curl 与 web_fetch 皆失败） |
| zhuanlan.zhihu.com/p/2095560295930508953（DeepSeek 官方知乎技术博客） | **失败** | HTTP 403；r.jina.ai 代理亦超时 |
| zhuanlan.zhihu.com/p/2096167589596619255（第三方解读） | **失败** | HTTP 403 |
| huggingface.co 直连 | **失败**（改用 hf-mirror.com 镜像） | 连接超时；镜像可取到同一 raw 文件 |
| www.qbitai.com（量子位）搜索 | **失败** | HTTP 403 |
| DeepSeek 官方 X / Twitter 公告原文 | **未能取证** | 二手媒体引用其原话"DeepInfer, our in-house inference framework, now fully open source"，原始推文本次未能直接抓取，**标为尚未证实** |
| IT之家 / 机器之心 / 36氪 / 每日经济新闻 原文 | **未定位到可抓取原文** | 站内检索接口返回通用结果页；相关二手转述数字已在 facts.md 中标注来源层级 |
| Bilibili BV1ZM1zzuErW | **未抓取** | 视频页未取证，其内容不作为事实来源 |

## 制作说明

- 规格：107.1 秒（≤1200，目标区间 100–130 s，以口播实测 105.581 s + 1.519 s 呼吸为准）· 横屏 · 1920×1080 · 30 fps
- 受众 / 平台：关心 AI 基础设施的开发者与科技从业者；发布在个人站 dachui61.github.io（短片栏目）。
- 风格：无人值守，代理自选方向（见下方「本期无人值守决策记录」）。风格帧已渲出并存在
- 品牌：无企业品牌要求。主色 #E9A13B（琥珀，推理引擎）；强调色按对象身份分配。
- 内容依据：research/facts.md 的 14 条可上屏事实（全部可回指来源）；github.com/deepseek-ai/DeepInfer

