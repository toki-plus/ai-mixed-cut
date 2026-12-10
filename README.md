# AI Mixed Cut

[简体中文](./README.md) · [English](./README_en.md)

把授权参考视频里的口播文案沉淀成 **主题、叙事框架、金句** 三类素材库。用这套素材库重组新稿，再配上可用的本地视频片段、旁白和字幕，批量输出可供复核的竖屏成片。

> 本仓库展示桌面工作流的设计、功能和界面。完整程序与运行配置未公开。

**导航** · [适用场景](#项目背景与适用人群) · [功能](#功能一览) · [操作](#使用流程) · [文件输出](#输出文件) · [常见问题](#常见问题) · [联系](#联系作者)

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-mixed-cut/main/images/cover_software.png" alt="AI Mixed Cut 桌面界面，展示文案、音频、视频和执行模块" width="800"/>
</p>

## 项目背景与适用人群

不少团队存了大量历史视频和脚本。重新做一条内容时，编辑要从旧稿找选题和叙事方法，自己改写，再在配音、字幕和剪辑工具之间传递多个文件。原始参考一直能找到，提炼出来的写法却难以复用。AI Mixed Cut 把文案拆解的结果存成独立文件，让选题、结构和表达可以积累；同时把配音和合成接到同一套批处理里。

| 适用人群 | 适用任务 |
| --- | --- |
| 有授权内容库存的运营团队 | 从旧稿复用选题和框架，为多个新稿统一配置配音、字幕和渲染 |
| 剪辑师、内容编辑 | 快速预览口播初稿，从多个本地素材组组织片段，拿到单独的 MP3 与 SRT |
| 产品与技术团队 | 验证文案、语音、字幕、合成各环节的输入输出，评估外部服务和人工复核的位置 |

## 项目亮点与定位

- **可复用的文案素材库。** 每次解构留下三份 JSON，后续批次可以继续使用，选题积累不会随聊天窗口关闭而丢失。
- **先看一条，再跑一批。** 单次重构在界面显示可审阅的新稿和标题信息，批量工作流复用同一素材库和媒体配置。
- **以本地素材组组织画面。** 用户决定片段来自哪些目录、组间顺序和截取方式。参考链接用于提取文案，成片画面取自已准备的本地素材。
- **同时交付成片和可编辑中间文件。** MP3、SRT、MP4 和发布文案各有文件，便于把配音、字幕或成片交给下游继续处理。

| 工作方式 | 适用场景 |
| --- | --- |
| [通用时间线编辑器](https://www.capcut.com/tools/script-to-video-maker) | 逐镜头剪辑、调整时间线与画面细节，也可从一份脚本开始制片 |
| [AI TTV Workflow](https://github.com/toki-plus/ai-ttv-workflow) | 围绕已有或人工编辑的文案制作口播视频，配置封面和视觉元素 |
| **AI Mixed Cut** | 把多份参考稿拆成可复用结构，再重组成新稿，并用本地素材组批量生成带配音和字幕的竖屏视频 |

## 功能一览

| 模块 | 功能与控制项 |
| --- | --- |
| 参考文案提取 | 豆包会话入口。逐行输入获得授权的抖音分享链接，将成功提取的口播文案保存为 JSON |
| 文案解构 | 提炼主题、目标读者与选题价值，归纳叙事框架，整理可复用句式 |
| 脚本重构 | 从三类素材中组合生成新稿。输出口播稿、视频标题、标签、封面主标题和副标题，可单次预览 |
| 配音 | Edge TTS 音色列表，按语言和性别筛选，调节语速、音量和音调，写入 MP3 |
| 字幕 | 按配音时间轴生成 SRT，合成前可优化行宽和换行。支持仅标题、仅字幕、标题加字幕、关闭标题字幕四种显示方案 |
| 视频素材组 | 从每个本地目录选取 MP4 或 MOV，支持组间顺序或打乱，支持原始时长、固定时长和从随机起点截取 |
| 画面与声音 | 可选择转场、背景模糊、缩放位移、淡入淡出、色彩调整、画中画、蒙版和进度条。支持从本地素材添加背景音乐并调节音量 |
| 批处理与编码 | 设置总生成数、每批数量及渲染并发，查看日志、进度与设备负载。FFmpeg 输出 1080 × 1920 竖屏 H.264 视频，提供 CPU 和受支持设备的 NVIDIA NVENC 编码 |

## 使用流程

1. **准备输入。** 准备有权使用的参考视频链接和本地素材组，每组选择一个有效目录。桌面程序的独立文案步骤也会校验素材目录。
2. **提取与解构。** 登录或刷新豆包会话，逐行粘贴链接，再点“开始提取”和“开始解构”。已有内容完整的三份素材库文件时，可复用现有库。
3. **预览新稿。** 点击“开始重构（单次测试）”，先看标题、标签、口播稿和封面文案，再确认这一批应采用的素材和风格。
4. **完成媒体设置。** 选择配音，配置组间拼接方式与目标片段长度。需要标题、字幕、音乐或转场时，在视频模块启用相应选项。
5. **运行和复核。** 设置生成数量和每批数量，点击“开始工作流”。完成后打开生成目录核对实际成片、字幕和配套文案。

## 输出文件

| 路径 | 内容 |
| --- | --- |
| `output/stage_content/extracted_scripts.json` | 成功提取的参考口播文案 |
| `output/stage_content/topics.json`、`frameworks.json`、`golden_sentences.json` | 三类文案素材库 |
| `output/stage_content/mp3/` 与 `output/stage_content/srt/` | 配音，以及与音频时间轴对应的字幕 |
| `output/final/<序号>_<标题>.mp4` | 竖屏成片 |
| `output/final/<序号>_<标题>.txt` | 尝试随成片写出的标题、标签、口播稿和封面文案 |

## 技术架构

```text
PyQt 桌面界面 → 批次调度
├─ 豆包会话 → 提取、解构、重构 → JSON 文案库
├─ Edge TTS → MP3 与 SRT
└─ 本地素材组 + 配音 + 字幕 → FFmpeg → MP4 与配套文案
```

文案生成受外部会话可用性影响，提取阶段会跳过无法解析或没有文案的链接。部分响应超时可重试，单条 TTS 最多尝试三次。批处理的关键步骤失败会停止工作流。单条音频或视频失败会写日志，其他成功任务仍可产出文件。

## 常见问题

- **能不能直接开始重构？** 三份素材库文件需存在，内容可解析且均有可用数据。单次重构可先确认库是否适合这一轮选题。
- **为什么没有字幕、标题或音乐？** 对照渲染模式和对应资源。标题与字幕需要字体，字幕需要可用 SRT，背景音乐需要可用的本地音乐文件。
- **为什么生成数量少于设定数量？** 目标数是计划数。素材、配音或渲染失败会减少成片，以输出目录和日志为准。
- **如何使用模板和素材？** 请确保拥有文本、音频、字体和画面的使用和改编权限。对生成稿和成片进行人工复核后再发布。

## 📂 更多项目

- [video-mover](https://github.com/toki-plus/video-mover) — 多平台内容分发自动化流水线：素材处理、文案生成、定时调度与多平台适配
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 受控执行框架：工具约束、风控规则、状态管理与异步桥接
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — 面向 MT5 的 AI 交易助手与 EA 工程化框架
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — 跨境电商批量物流追踪与 Excel 报告自动化
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — 网易云音乐下载桌面应用：扫码登录、下载队列、ID3 元数据写入

## 许可证

公开仓库采用 MIT 许可证，具体条款见 [LICENSE](https://github.com/toki-plus/ai-mixed-cut/blob/main/LICENSE)。

## 联系作者

- 邮箱 · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)
- 微信 · 扫码联系，请注明项目名称和来意。

<img src="https://raw.githubusercontent.com/toki-plus/ai-ttv-workflow/main/assets/images/wechat.png" alt="Toki 的微信联系二维码" width="180"/>
