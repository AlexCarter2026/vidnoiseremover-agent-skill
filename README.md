# VidNoiseRemover Agent Skill (`vidnoiseremover-agent-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy)** powered by [VidNoiseRemover](https://vidnoiseremover.com).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. VidNoiseRemover Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Video Background Noise Remover (Lossless Video Copy)](https://vidnoiseremover.com/remove-background-noise-from-video) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/vidnoiseremover-agent-skill.git ~/.claude/skills/vidnoiseremover-agent-skill
```

Then invoke the skill whenever your task involves video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy). The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Video Track Policy** | `-c:v copy (0% generation loss)` | Preserves original 4K/10-bit/HDR frames and runs 20x faster than full re-encode |
| **Cleaned Audio Bitrate** | `AAC 192–320 kbps or PCM 24-bit` | Avoids introducing low-bitrate metallic swishing |
| **Sample Rate Lock** | `48,000 Hz` | Prevents gradual lip-sync drift on 29.97/59.94 fps camera clips |
| **A/V Sync Tolerance** | `<= +/- 20 ms` | Imperceptible lip-sync offset on talking-head video |
| **Output Loudness** | `-14 LUFS (YouTube) / -16 LUFS (Shorts)` | Consistent dialogue volume across cuts |
| **MP4 Streaming Header** | `-movflags +faststart` | Instant web/mobile playback start |

## Supported Formats

- **Primary Formats**: MP4 (H.264/HEVC video copy + AAC 192–320 kbps), MOV (ProRes/H.264 + PCM 24-bit), MKV, WebM (Opus)
- **Verification Standard**: Aligned with [VidNoiseRemover Verification Methodology](https://vidnoiseremover.com/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Outdoor 4K iPhone Vlog Wind & Traffic Cleanup (Zero Video Re-Encode)) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Classroom / Conference Lecture Series (12 MP4s with Projector Fan Hum)) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Fixing Lip-Sync & Clipping on Dual-System Screen-Recorded Tutorial) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [VidNoiseRemover](https://vidnoiseremover.com)
- **Primary Workflow Tool**: [AI Video Background Noise Remover (Lossless Video Copy)](https://vidnoiseremover.com/remove-background-noise-from-video)
- **Quality & Testing Methodology**: [VidNoiseRemover Methodology](https://vidnoiseremover.com/methodology)
- **Maintainer**: [Alex Carter](https://vidnoiseremover.com/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/-5Xy3ogMNQw)

## License

MIT — see [`LICENSE`](./LICENSE).
