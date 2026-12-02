# VidNoiseRemover Production Troubleshooting Matrix

Common real-world failure modes encountered during **video background noise removal (wind, AC, traffic, hum) with zero-reencode lossless video-track remuxing (-c:v copy)**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **4K camera footage turns blurry or takes 15 minutes to export** | Accidentally re-encoding video track when only audio needed denoising | Always remux with -c:v copy so video frames remain bit-identical to the original camera file. |
| 2 | **Gradual lip-sync drift after 10 minutes** | VFR (Variable Frame Rate) smartphone clip remuxed against mismatched 44.1 kHz audio | Keep cleaned audio at exact 48,000 Hz and preserve original container PTS timestamps. |
| 3 | **Wind rumble still audible on headphones** | Sub-100 Hz wind buffeting left untouched below vocal fundamentals | Apply an 85 Hz high-pass filter combined with neural wind-noise suppression. |
| 4 | **HDR / iPhone Dolby Vision looks washed out after export** | Video filter chain stripped HDR10/HLG color metadata | Use lossless -c:v copy remuxing so all color_primaries, color_trc, and Dolby Vision metadata survive intact. |
| 5 | **Missing audio on Windows Media Player or QuickTime** | Muxed Opus or FLAC inside an .mp4 container | Use AAC-LC (192–256 kbps, 48 kHz) for MP4 and PCM s24le for ProRes MOV. |
| 6 | **Background music accidentally erased along with AC hum** | Full vocal-isolation mode used on a clip with intentional BGM | Separate dialogue before adding BGM in the NLE, or use light stationary-noise reduction mode. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [VidNoiseRemover Verification Methodology](https://vidnoiseremover.com/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
