# AI Mixed Cut · From reference scripts to batch video exports

[简体中文](./README.md)

AI Mixed Cut is an AI-assisted video editing workflow. It organizes reference transcripts into topics, narrative structures, and notable lines, then uses that library to draft scripts for a new topic. Review one draft in the app, or choose a voice and local footage to render subtitled videos in a batch.

[Screenshot](#screenshots-and-demo) · [Walkthrough](#from-transcripts-to-batch-rendering) · [Outputs](#output-files) · [Contact](#contact)

## Background

Even with reference material and licensed footage on hand, producing a video on a new topic takes time. Someone still has to organize the story, choose shots, record narration, and align the subtitles. This workflow handles references and local footage in separate stages. Review the new script before spending time on rendering.

## Who it is for

- Creators adapting material into new narrated videos.
- Teams with an authorized footage library that want to explore batch narration, subtitles, and editing.
- Developers studying how to keep script and output review in an AI-assisted editing process.

## Example workflow

Suppose you want two educational clips on the same topic. Organize a few reference transcripts, extract useful narrative structures, and draft one script to review its focus. Then choose a suitable group of local footage, select a voice, and render the batch. Compare the exported videos with the accompanying text to check the subtitles and visuals.

## Screenshots and demo

<p align="center">
  <img src="./images/cover_software.png" alt="Main application interface" width="800"/>
  <br>
  <em>Main interface: the modular workflow — content analysis, script recomposition, audio generation, and video composition — is visible at a glance.</em>
</p>

## From transcripts to batch rendering

### Extract reference transcripts

Sign in to or refresh the Doubao session in the app. Paste one authorized Douyin reference share link per line and start extraction. Readable transcripts go into `extracted_scripts.json`. Unparseable links and videos without usable transcripts are skipped. The interface also requires a valid local footage directory for standalone text steps.

### Build a library and review one script

The analysis step separates the input into topics, narrative structures, and notable lines, saved as `topics.json`, `frameworks.json`, and `golden_sentences.json`. If you already have a usable library, you can go straight to script generation. A single draft appears in the app with a title, tags, narration, and cover text, so you can edit it before rendering.

### Choose narration and footage, then render

Pick a voice and configure at least one valid local footage group. Set the total video count and the number of items to handle per batch. The renderer selects MP4 or MOV clips from the footage groups, cuts and assembles them, and can add titles, subtitles, and background music. Reference links supply transcripts. The video clips come from the local footage groups.

## Output files

| Location | Contents |
| --- | --- |
| Library JSON files | Extracted transcripts, topics, structures, and notable lines for review. |
| `output/stage_content` | Structured scripts, MP3 narration, and SRT subtitles used for rendering. |
| `output/final` | Rendered videos. The app also attempts to write a matching TXT with the title, tags, narration, and cover text. |

The writing service retries some timeouts, and each narration item can be attempted up to three times. Failure in a required stage stops the batch. Individual narration or rendering failures are logged. Progress counts scheduled work, so check the final output folder for the number of videos actually produced.

## Availability

This repository contains the public write-up and desktop screenshots. The workflow was checked against a historical source copy. Use materials you have permission to adapt, and review the factual claims, footage, and subtitles before publishing.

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
