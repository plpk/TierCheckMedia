# TierCheckMedia: AI Content Production System

An AI-powered content production framework designed by a single creator, integrating custom GPT engineering, voice cloning, AI-generated music, and short-form video production into a repeatable pipeline.

## Overview

TierCheckMedia is a solo-creator content system designed to produce short-form documentary-style video at scale. Every component of the pipeline, from scriptwriting to voiceover to background music, is AI-augmented, with a human creator handling cinematography, editorial judgment, and final assembly.

The system was designed through weeks of iterative context engineering and workflow design, then validated with real audience data on TikTok.

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                  CONTENT PIPELINE                     │
│                                                       │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────┐ │
│  │  Custom GPT  │───▶│  ElevenLabs  │───▶│  CapCut  │ │
│  │  (Scripts)   │    │  (Voice +    │    │  (Edit + │ │
│  │              │    │   Music)     │    │  Publish) │ │
│  └─────────────┘    └──────────────┘    └──────────┘ │
│        │                                      ▲       │
│        ▼                                      │       │
│  ┌─────────────┐                     ┌────────────┐  │
│  │  Time-coded  │                     │  B-Roll    │  │
│  │  shot lists  │                     │  (DJI Osmo │  │
│  │  + captions  │                     │  / iPhone) │  │
│  └─────────────┘                     └────────────┘  │
└─────────────────────────────────────────────────────┘
```

### Custom GPT (Script Engine)

A purpose-built ChatGPT custom GPT refined through weeks of daily iteration. Engineered to produce short-form video scripts with:

- **Time-coded script beats** with synchronized shot lists
- **TTS-ready voiceover blocks** optimized for ElevenLabs at ~125 WPM
- **Platform-specific captions** where on-screen text and voiceover are intentionally different
- **Hook taxonomy** · 8 classified opening archetypes, each with structural formulas
- **Voice design** built around a defined editorial persona
- **Anti-detection engineering** · sentence length variation, concrete noun density, measurement frequency, structural unpredictability
- **Dual mode system** · Viral Mode (reach-optimized) vs. Art Mode (depth-optimized)
- **Multiple operating modes** · concept generator, footage-driven scripting, comment reply module

### Voice & Audio (ElevenLabs)

- **AI Voice Clone** · Hyper-realistic clone trained on ~2 hours of recorded speech. Full commercial rights retained under Creator Plan.
- **AI-Generated Music** · Original background tracks generated per video. All commercial-use licensed.

### Production

- **Cinematography:** Solo-shot B-roll using DJI Osmo Pocket 3 and iPhone
- **Editing:** CapCut with layered AI voiceover and music
- **Turnaround:** Under 2 hours shoot time per piece

## Results

First ~15 days of the primary channel (IslandTierCheck) on TikTok:

| Metric | Result |
|--------|--------|
| Combined views | 80,000+ |
| Likes | 6,700+ |
| Engagement rate | 8.4% |
| Industry avg (small accounts) | ~4% |
| Top video | 41,000 views |
| Second video | 23,000 views |
| Third video | 11,000 views |
| Followers | 239 |

The engagement rate was more than double the industry average for accounts of comparable size. Content consistently reached the For You Page algorithm.

Both channels are currently hibernated due to time and financial constraints.

## Brand Structure

- **TierCheckMedia** · Parent brand
- **IslandTierCheck** · Puerto Rico documentary-style content (primary)
- **TechTierCheck** · Technology content (secondary, deprioritized)

All content is faceless/anonymous format. No personal identity is attached to the public channels.

## Tools Used

| Tool | Purpose |
|------|---------|
| ChatGPT (Custom GPT) | Script generation, hook engineering, content strategy |
| ElevenLabs | Voice cloning, AI music generation |
| CapCut | Video editing and assembly |
| DJI Osmo Pocket 3 | Primary B-roll camera |
| iPhone | Secondary camera |
| TikTok | Distribution platform |

## What This Demonstrates

1. **Context engineering** · Iterative GPT customization over weeks, with structured output formats, voice design, and anti-detection measures
2. **AI tool integration** · Combining LLMs, voice cloning, and generative audio into a single production workflow
3. **Measurable results** · Real audience metrics validating the system's output quality
4. **Systems thinking** · Documented, repeatable pipeline designed from scratch by a single operator

## Note on Intellectual Property

The custom GPT configuration is proprietary and is not included in this repository. This repo describes the system at an architectural level: the workflow design, tools, and results. The underlying context engineering and configuration details are retained as private IP.

© 2026 Louis Kunasek. All rights reserved.

## Author

**Louis Kunasek** · [GitHub](https://github.com/plpk) · [LinkedIn](https://www.linkedin.com/in/LouisKunasek) · Louis.Kunasek@outlook.com
