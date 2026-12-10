# AI Mixed Cut

[简体中文](./README.md) · [English](./README_en.md)

Turn narration from authorized reference videos into a reusable library of **topics, narrative frameworks, and memorable lines**. Recombine those elements into new scripts, then batch-render reviewable vertical videos with local footage, voiceovers, and subtitles.

> This repository documents the desktop workflow, features, and interface. The full implementation and runtime configuration are private.

**Contents** · [Who it is for](#background-and-audience) · [Features](#features) · [Workflow](#workflow) · [Outputs](#output-files) · [FAQ](#faq) · [Contact](#contact)

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-mixed-cut/main/images/cover_software.png" alt="AI Mixed Cut desktop interface with script, audio, video, and run controls" width="800"/>
</p>

## Background and Audience

Teams often have useful videos and scripts on hand. Making a new piece still means finding a topic and narrative structure, drafting new copy, and moving files among voiceover, subtitle, and editing tools. AI Mixed Cut saves the results of script breakdown as independent files, so useful writing patterns can carry into future batches. Voice synthesis and rendering then use the same desktop workflow.

| Audience | What it helps with |
| --- | --- |
| Content teams with an authorized library | Reuse themes and structures from older scripts and apply consistent voice, subtitle, and render settings across a batch |
| Video editors and copy editors | Preview a narration draft, assemble clips from multiple folders, and retain separate MP3 and SRT files |
| Product and engineering teams | Inspect inputs and outputs at each stage and identify where service dependencies and human review affect the workflow |

## Highlights and Positioning

- **A reusable writing library.** Each breakdown produces three JSON files that future batches can load independently.
- **Preview one script before running a batch.** A single reconstruction displays a reviewable draft and its metadata. Batch processing reuses the library and the same media settings.
- **Local footage groups.** Users choose which folders supply footage, group order, and how clips are cut. Reference links supply narration text. Footage for the finished video comes from the configured local groups.
- **Finished video and editable intermediate files.** MP3, SRT, MP4, and copy files can be handed off separately for further editing.

| Workflow | Best suited to |
| --- | --- |
| [General-purpose timeline editor](https://www.capcut.com/tools/script-to-video-maker) | Shot-by-shot editing, timeline adjustments, or producing a video from a script |
| [AI TTV Workflow](https://github.com/toki-plus/ai-ttv-workflow) | Making narrated videos from supplied or manually edited copy with cover and visual settings |
| **AI Mixed Cut** | Extracting reusable structures from multiple references, drafting new scripts, and assembling narrated vertical videos in batches from local footage |

## Features

| Area | Capabilities and controls |
| --- | --- |
| Reference extraction | Use a Doubao session and one authorized Douyin share link per line. Successful narration extractions are saved as JSON |
| Script breakdown | Distill topics, intended audiences, and value propositions. Capture narrative frameworks and reusable lines |
| Script reconstruction | Combine elements from the three library files into a narration draft, video title, tags, and main and secondary cover text. Preview a single draft |
| Voice synthesis | Filter Edge TTS voices by language and gender, and adjust speed, volume, and pitch. Audio is saved as MP3 |
| Subtitles | Generate time-aligned SRT and adjust line breaks before rendering. Choose titles, subtitles, both, or neither |
| Footage groups | Select MP4 or MOV clips from local folders. Keep or shuffle group order. Use original length, a fixed cut, or a cut at a random offset |
| Visual and audio options | Choose transitions, background blur, zoom and pan, fades, color adjustments, picture-in-picture, masks, and a progress overlay. Optional local background music has a volume control |
| Batch processing and encoding | Set total quantity, items per batch, and rendering concurrency. View logs, progress and resource usage. FFmpeg outputs 1080 × 1920 portrait H.264 video with CPU encoding or NVIDIA NVENC on supported hardware |

## Workflow

1. **Prepare inputs.** Gather authorized reference links and configure a valid local folder for each footage group. Standalone script actions in the desktop UI also check the configured folders.
2. **Extract and break down.** Sign in to Doubao or refresh the session. Paste one link per line, then run extraction and breakdown. Reuse the three library files when they already contain usable material.
3. **Preview a new draft.** Run a single reconstruction and review the title, tags, narration, and cover copy. Use the preview to choose the footage and style for the batch.
4. **Set up media.** Choose a voice, group order, and clip duration. Set up titles, subtitles, music, and transitions as needed.
5. **Run and review.** Set the total number and batch size, then start the workflow. Open the output directory to inspect the completed videos and accompanying files.

## Output Files

| Path | Contents |
| --- | --- |
| `output/stage_content/extracted_scripts.json` | Successfully extracted reference narration |
| `output/stage_content/topics.json`, `frameworks.json`, `golden_sentences.json` | The three script library files |
| `output/stage_content/mp3/` and `output/stage_content/srt/` | Generated voiceovers and time-aligned subtitles |
| `output/final/<index>_<title>.mp4` | Finished vertical video |
| `output/final/<index>_<title>.txt` | Companion copy written when possible with title, tags, narration, and cover text |

## Architecture

```text
PyQt desktop interface → batch controller
├─ Doubao session → extraction, breakdown, reconstruction → JSON script library
├─ Edge TTS → MP3 and SRT
└─ Local footage + voiceover + subtitles → FFmpeg → MP4 and companion copy
```

Script generation depends on the external session. Extraction skips responses that are unusable or contain no script. Certain timeouts can be retried, and each voiceover gets up to three attempts. A failed critical step can stop the workflow. Individual audio or video failures are logged, while successful items can still produce files.

## FAQ

- **Can I start with reconstruction?** Yes, once all three library files exist, parse successfully, and contain usable entries. Run a single preview to evaluate the library for the next batch.
- **Why are subtitles, titles, or music missing?** Check the render mode and the required resources. Text overlays need fonts, subtitles need an SRT file, and background music needs a usable local audio file.
- **Why did I get fewer videos than requested?** The quantity is a target. Footage, voiceover, or render failures can reduce the final count. Check the output directory and logs.
- **What can I reuse?** Use text, audio, fonts, and footage you have permission to adapt. Review generated copy and videos before publishing.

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

## License

The public repository uses the MIT License. See [LICENSE](https://github.com/toki-plus/ai-mixed-cut/blob/main/LICENSE) for the terms.

## Contact

- Email · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)
- WeChat · Scan the code and include the project name and the reason for reaching out.

<img src="https://raw.githubusercontent.com/toki-plus/ai-ttv-workflow/main/assets/images/wechat.png" alt="Toki’s WeChat contact QR code" width="180"/>
