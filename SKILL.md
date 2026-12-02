---
name: vidnoiseremover-agent-skill
description: Plan, execute, and QA video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy) using VidNoiseRemover production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://vidnoiseremover.com
---

# VidNoiseRemover Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy)**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (MP4 (H.264/HEVC video copy + AAC 192–320 kbps), MOV (ProRes/H.264 + PCM 24-bit), MKV, WebM (Opus)).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Video Track Policy** | `-c:v copy (0% generation loss)` | Preserves original 4K/10-bit/HDR frames and runs 20x faster than full re-encode |
| **Cleaned Audio Bitrate** | `AAC 192–320 kbps or PCM 24-bit` | Avoids introducing low-bitrate metallic swishing |
| **Sample Rate Lock** | `48,000 Hz` | Prevents gradual lip-sync drift on 29.97/59.94 fps camera clips |
| **A/V Sync Tolerance** | `<= +/- 20 ms` | Imperceptible lip-sync offset on talking-head video |
| **Output Loudness** | `-14 LUFS (YouTube) / -16 LUFS (Shorts)` | Consistent dialogue volume across cuts |
| **MP4 Streaming Header** | `-movflags +faststart` | Instant web/mobile playback start |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via VidNoiseRemover

Direct interactive or API/MCP processing through [AI Video Background Noise Remover (Lossless Video Copy)](https://vidnoiseremover.com/remove-background-noise-from-video) (platform overview: [VidNoiseRemover](https://vidnoiseremover.com)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
