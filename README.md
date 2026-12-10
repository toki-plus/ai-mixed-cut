# AI Mixed Cut · 从参考文案到批量成片

[English](./README_en.md)

AI Mixed Cut 是一套 AI 视频再编辑工作流。它先把参考视频的口播文案整理成主题、叙事框架和金句素材库，再按新选题重组脚本。你可以只生成一篇稿子看效果，也可以选配音和本地素材，批量合成带字幕的视频。

[看界面](#界面与操作演示) · [看完整流程](#从文案提取到批量合成) · [查看交付物](#输出文件) · [联系作者](#联系作者)

## 项目背景

手里有一批参考内容和已经获授权的画面，做一个新主题时，最耗时的可能是重新找文案思路、组织镜头、配音和对字幕。这个项目把参考文案与本地视频素材放在两个阶段处理。编辑可以先确认稿子是否合适，再花时间渲染成片。

## 适用人群

- 需要从已有主题重新组织口播内容的创作者。
- 管理授权素材库，想试用批量配音、字幕和合成流程的视频团队。
- 想研究 AI 辅助剪辑如何保留人工审稿和预览环节的开发者。

## 实际使用示例

假设要给同一个主题做两条不同的知识短视频。先整理几条参考口播，拆出能复用的内容结构，再生成一篇新稿检查是否偏题。确认后选择适合这个主题的本地画面组和配音，批量合成。拿到视频后，再对照配套文案核对字幕和画面。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_software.png" alt="软件主界面" width="800"/>
  <br>
  <em>软件主界面：内容分析、脚本重组、音频生成、视频合成的模块化工作流清晰可见。</em>
</p>

## 从文案提取到批量合成

### 提取参考口播

在界面登录或刷新豆包会话，逐行填入能合法使用的抖音参考视频分享链接，再开始提取。可读取的文案写到 `extracted_scripts.json`，解析失败或没有文案的链接会跳过。界面还要求先选一个有效的本地素材目录，即使这次打算只做文案。

### 建素材库并试一篇新稿

解构阶段把内容拆成主题、框架、金句三类，分别写入 `topics.json`、`frameworks.json` 和 `golden_sentences.json`。已经有可用素材库时，可以直接进入重构。单次重构会在界面显示一篇结果，包括标题、标签、口播稿和封面文案。这时可以先改稿，不用先生成视频。

### 选配音、选画面、批量渲染

选择配音和至少一个有效的本地素材组，再配置目标成片数与每批处理量。合成会从素材组挑选 MP4 或 MOV，按设置裁切、拼接，可叠加标题和字幕，也可以加入背景音乐。参考链接提供文案素材，成片画面来自本地素材组。

## 输出文件

| 位置 | 内容 |
| --- | --- |
| 素材库 JSON | 原始提取文案、主题、框架和金句，可供人工核对。 |
| `output/stage_content` | 合成用的结构化文案、配音 MP3 和 SRT 字幕。 |
| `output/final` | 最终视频。程序还会尝试生成同名 TXT，记录标题、标签、口播稿和封面文案。 |

文案服务超时会有限重试，单条配音最多尝试三次。关键步骤失败会停止批次，单条配音或渲染失败会记录日志。任务进度按计划数量计算，实际成功数量以成片目录里的文件为准。

## 公开状态

本仓库公开的是项目说明和界面展示，流程已经过历史源码副本核对。案例以拥有相应使用和改编权限的内容为前提。画面、事实和字幕需要在发布前人工核对。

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

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎通过[我的 GitHub 主页](https://github.com/toki-plus)联系我。

## 许可证

详见仓库中的 [LICENSE](./LICENSE)。
