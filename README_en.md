# AI Mixed Cut

An AI-assisted video-workflow case study for authorized content repurposing.

The solution follows a material-analysis, structuring, script recomposition, speech-generation, and video-composition process. It explores how content teams can improve reuse of existing assets while keeping human review in control.

> This repository is a curated public case study. It contains the solution description and interface examples, but not the complete implementation. All source material must be legally authorized for use and adaptation.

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

### 1. Content Analysis

- Extract editable text and timeline information
- Organize assets by topic, argument, and structure
- Preserve source references for traceability and review

### 2. Script and Audio

- Produce candidate scripts within explicit content constraints
- Configure voice, speed, pitch, and pauses
- Preserve intermediate files for manual editing

### 3. Video Composition

- Manage source folders by topic
- Assemble video and audio according to script structure
- Provide parameterized rendering and batch-task entry points

## Technical Considerations

- Treat AI outputs as candidates, not publish-ready material
- Preserve source, authorization, and processing records
- Separate browser automation, model calls, and media processing into clear boundaries
- Plan for external-service failures, timeouts, and interface changes

## Interface Example

![Application interface](./images/cover_software.png)

## Project Status

This repository presents the workflow design and product prototype. The complete implementation is not public because it contains third-party configuration and non-public business logic.

## Responsible Use

- Process only text, audio, and video with appropriate authorization.
- AI-generated content requires factual, copyright, and brand review.
- Users must comply with platform rules, provider terms, and applicable laws.

## License

See [LICENSE](./LICENSE).
