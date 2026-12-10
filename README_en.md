# AI Mixed Cut · From an authorized media library to a new video

[简体中文](./README.md)

When a team has a large library, finding material for a new topic can take longer than editing it. This case study shows how to organize authorized footage into topics, narrative structures, and shots, then turn the selected material into a new script, voiceover, and video.

The public repository contains the workflow write-up and a desktop screenshot. Use it as a workflow design reference.

[Screenshots](#screenshots-and-demo) · [Workflow](#using-the-interface-and-workflow) · [Contact](#contact)

## Example workflow

Start with a new topic, find useful shots in the library, and check how the draft script relates to the source material. Review the picture, narration, and provenance after assembly.

## Screenshots and demo

<p align="center">
  <img src="./images/cover_software.png" alt="Main application interface" width="800"/>
  <br>
  <em>Main interface: the modular workflow — content analysis, script recomposition, audio generation, and video composition — is visible at a glance.</em>
</p>

## Using the interface and workflow

### Organize usable footage

The screenshot starts with source material, draft text, and settings. Identify which footage can be reused, what it says, and where each moment appears. Keep source references so reviewers can locate the original context.

### Build a new script from the library

The case study organizes topics, narrative structures, and quotes separately. Choose a new topic, pick a structure, and use the footage to draft the script and title. The script and subtitles give editors intermediate material to review.

### Assemble and review

Review narration, subtitles, and shots separately. After assembly, check for misleading cuts, subtitle errors, and proper rights to each clip. These steps describe the published case study and interface.

## Problem Context

Content teams often accumulate large volumes of video, copy, and audio without a consistent structure. Finding relevant segments, organizing themes, drafting new scripts, and assembling outputs requires repetitive work across several tools.

The solution separates the workflow into independently verifiable modules with explicit inputs and outputs.

## Intended Users

- Content operations teams managing large historical media libraries
- Editors breaking long-form content into focused topics
- Product and technical teams validating AI-assisted content workflows

## Solution Flow

```text
Authorized source material
    -> Content extraction
    -> Structure analysis
    -> Material library
    -> Script recomposition
    -> Speech generation
    -> Video composition
    -> Human review
```

## Main Modules

### 1. Content Analysis and Structured Material Library

- Extract editable text and timeline information while preserving source references for traceability and review.
- Deconstruct video content along three dimensions into a reusable, structured material library:
  - **Topic decomposition**: distills core subjects, target audiences, and value propositions into `topics.json`;
  - **Framework decomposition**: abstracts narrative structures and content formulas into `frameworks.json`;
  - **Sentence decomposition**: curates high-quality, broadly applicable sentences into `golden_sentences.json`.
- The library is persisted as JSON files that later modules can read independently, and that editors can curate and version.

### 2. Script Recomposition and Audio Generation

- Combine "topic + framework + sentence" entries from the library and generate candidate scripts with a model under explicit content constraints; titles and tags are drafts only and require human approval before use.
- Integrate Edge TTS for multilingual voices with adjustable speed, pitch, and volume; timeline-aligned `.srt` subtitles are produced alongside the audio.
- Subtitles go through a second-pass segmentation step that optimizes line breaks by semantics and layout. All intermediate files are preserved so editors can revise and re-run downstream steps.

### 3. Video Composition

- Manage multiple source folders by topic; assemble clips sequentially or randomly, with per-clip fixed, randomized, or original durations.
- Optional visual treatments — LUT color grading, dynamic zoom, random rotation, background blur, mask overlays, and `xfade` transitions — support differentiated re-creation of source material.
- NVIDIA (NVENC) hardware encoding accelerates rendering; parameterized rendering and batch-task entry points are provided, and each module can run independently for debugging and verification.

## Technical Considerations

- Treat AI outputs as candidates, not publish-ready material
- Preserve source, authorization, and processing records
- Separate browser automation, model calls, and media processing into clear boundaries
- Plan for external-service failures, timeouts, and interface changes

## Project Status

This repository presents the workflow design and product prototype. The complete implementation is not public because it contains third-party configuration and non-public business logic.

## Responsible Use

- Process only text, audio, and video with appropriate authorization.
- AI-generated content requires factual, copyright, and brand review.
- Users must comply with platform rules, provider terms, and applicable laws.

## 📂 More Projects

- [video-mover](https://github.com/toki-plus/video-mover) — Automated multi-platform content distribution pipeline: media processing, metadata generation, scheduling, platform adapters
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — Long-video smart triage: Whisper transcription + LLM scoring + human review
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — Desktop text-to-video workflow with human-in-the-loop checkpoints
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — Multi-model AIGC video pipeline orchestrating image, video and music services
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 controlled-execution framework: constrained tools, risk rules, state management
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — AI trading assistant and EA engineering framework for MetaTrader 5
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — Batch shipment tracking and Excel reporting for cross-border e-commerce
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — Experimental video re-creation tool based on high-frame-rate blending
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — Netease Cloud Music desktop downloader: QR login, queue, ID3 tagging

## Contact

If you’re interested in this project, consider giving it a star. Your support encourages me to keep improving it.

If you’d like to learn more, share feedback, or discuss a collaboration, you can reach me through [my GitHub profile](https://github.com/toki-plus).

## License

See [LICENSE](./LICENSE).
