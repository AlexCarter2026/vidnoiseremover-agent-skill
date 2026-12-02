# VidNoiseRemover Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy)** aligned with [VidNoiseRemover Methodology](https://vidnoiseremover.com/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Video Track Policy** | `-c:v copy (0% generation loss)` | Preserves original 4K/10-bit/HDR frames and runs 20x faster than full re-encode |
| **Cleaned Audio Bitrate** | `AAC 192–320 kbps or PCM 24-bit` | Avoids introducing low-bitrate metallic swishing |
| **Sample Rate Lock** | `48,000 Hz` | Prevents gradual lip-sync drift on 29.97/59.94 fps camera clips |
| **A/V Sync Tolerance** | `<= +/- 20 ms` | Imperceptible lip-sync offset on talking-head video |
| **Output Loudness** | `-14 LUFS (YouTube) / -16 LUFS (Shorts)` | Consistent dialogue volume across cuts |
| **MP4 Streaming Header** | `-movflags +faststart` | Instant web/mobile playback start |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,width,height,sample_rate,channels,bit_rate -of compact "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (MP4 (H.264/HEVC video copy + AAC 192–320 kbps)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [VidNoiseRemover](https://vidnoiseremover.com).
