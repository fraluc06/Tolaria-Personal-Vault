---
type: Note
related_to:
  - "[[video-encoding]]"
  - "[[svt-av1-essential-workflows]]"
url: https://github.com/nekotrix/SVT-AV1-Essential
_organized: true
---
# SVT-AV1 Essential \(nekotrix\) — parameters and defaults

> A fork of SVT-AV1 by @nekotrix with "sensible defaults" oriented toward perceptual quality and Quality-of-Life improvements.
> Reference version: **v4.0.1-Essential** \(based on mainline SVT-AV1 v4.0.1\).
> Binary: `SvtAv1EncApp` \(standalone — supports MP4/MKV input via bundled FFMS2, and IVF / WebM / MKV output\).
> Ready-made command lines built on these defaults: [[svt-av1-essential-workflows]].

---

## 1. Official Essential defaults \(verified against `Parameters.md` v4.0.1\)

Full table of Essential encoder defaults. Specifying any **already-default** value by hand is redundant.

### Base parameters

| Parameter | Default | Range | Notes |
| --- | --- | --- | --- |
| `--preset` | **4** | -1 to 13 | overridden by `--speed` if preset not specified |
| `--speed` | auto \(slow ≤1080p, medium \>1080p\) | slower/slow/medium/fast/faster → preset 2/4/5/6/8 | resolution-dependent |
| `--quality` | auto \(medium → CRF 30 ≤1080p / 35 \>1080p\) | higher/high/medium/low/lower → 20/25/30/35/40/45 | overrides `--crf` unless crf is set |
| `--crf` | **30** | 1-70 \(0.25 step\) | overrides `--quality` when specified |
| `--qp` | 30 | 1-63 | only used with `--aq-mode 0` |
| `--rc` | 0 \(CRF/CQP\) | 0/1/2 | 0=CRF, 1=VBR, 2=CBR |
| `--aq-mode` | 2 \(deltaq pred efficiency\) | 0/1/2 | 0 disables AQ |
| `--tune` | **1 \(PSNR\)** | 0-4 | 0=VQ, 1=PSNR, 2=SSIM, 3=IQ, 4=MS\_SSIM |
| `--fast-decode` | 0 | 0/2 | OFF by default |
| `--color-format` | 1 \(yuv420\) | 0-3 | only supported value |
| `--input-depth` | 8 | 8/10 | Essential forces 10-bit internally via HBD |
| `--profile` | 0 \(main\) | 0-2 | — |
| `--level` | 0 \(auto\) | 0, 2.0-7.3 | — |

### GOP / structure

| Parameter | Default | Range | Notes |
| --- | --- | --- | --- |
| `--keyint` | **-2** \(~5s auto\) | -2 to 2^31-1 | Essential places a keyframe every ~5s by default |
| `--min-keyint` | **-1** \(multiple of mini-gop\) | -1 to 2^31-1 | prevents keyframe spam |
| `--irefresh-type` | **2** \(KEY Frame / Closed GOP\) | 1/2 | 1=FWD Frame \(Open GOP\), 2=Key \(Closed\) |
| `--scd` | **1** \(ON\) | 0/1 | scene-change detection → intelligent keyframes |
| `--lookahead` | -1 \(auto\) | -1/0-32 | — |
| `--hierarchical-levels` | \<=M12: 5, else 4 | 2-5 | 2=3 layers, 5=6 layers |
| `--pred-struct` | 2 \(Random Access\) | 1/2 | 1=low delay, 2=random access |
| `--enable-dg` | **0** \(OFF\) | 0/1 | dynamic GOP — only enable when needed |
| `--startup-mg-size` | 0 \(OFF\) | 0/2/3/4 | — |

### Filters / psychovisual

| Parameter | Default | Range | Notes |
| --- | --- | --- | --- |
| `--enable-dlf` | **2** | 0-3 | deblocking loop filter \(3 = max accuracy, slower\) |
| `--enable-cdef` | **1** \(ON\) | 0/1 | CDEF — already on |
| `--enable-restoration` | **1** \(ON\) | 0/1 | Loop restoration — already on |
| `--enable-tf` | **1** \(ON\) | 0-2 | ALT-REF temporally filtered frames |
| `--tf-strength` | **1** | 0-4 | temporal filter strength |
| `--enable-mfmv` | -1 \(auto\) | -1/0/1 | motion field mv |
| `--scm` | 2 \(content adaptive\) | 0-3 | screen content detection |
| `--sharpness` | **1** | -7 to 7 | sharpness bias |
| `--sharp-tx` | **0** | 0/1 | OFF by default \(no-op to specify\) |
| `--max-tx-size` | 64 | 32/64 | — |
| `--tx-bias` | **0** | 0-3 | 0=off, 1=full, 2=tx size, 3=interp filter |
| `--complex-hvs` | **0** | 0/1 | high-complexity HVS model — enable for strong PSY |
| `--noise-norm-strength` | **0** | 0-4 | AC boost for fine detail retention |
| `--noise-adaptive-filtering` | **2** | 0-4 | 0=off, 1=on CDEF+restoration, 2=tune behavior, 3=CDEF only, 4=restoration only |
| `--enable-alt-cdef` | **0** | 0-3 | alternative CDEF trade-offs |
| `--luminance-qp-bias` | **10** | 0-100 | QP based on average luma \(dark scenes\) |
| `--ac-bias` | **0.25** | 0.0-8.0 | bias toward high-frequency error |
| `--adaptive-film-grain` | 0 | 0/1 | film-grain synthesis block-size adaptive |
| `--film-grain` | 0 | 0-50 | 0=off, 1-50 = grain denoising level |
| `--film-grain-denoise` | 0 | 0/1 | — |
| `--photon-noise` | 0 | 0-100000 | ISO for photon-noise table |
| `--photon-noise-chroma` | 0 | 0/1 | — |

### Quantization / temporal consistency

| Parameter | Default | Range | Notes |
| --- | --- | --- | --- |
| `--enable-qm` | **1** \(ON\) | 0/1 | quant matrices already enabled |
| `--qm-min` | **2** | 0-15 | min luma flatness \(0=most aggressive, 15=flat\) |
| `--qm-max` | **15** | 0-15 | max luma flatness |
| `--chroma-qm-min` | **4** | 0-15 | min chroma flatness |
| `--chroma-qm-max` | **15** | 0-15 | max chroma flatness |
| `--enable-variance-boost` | **1** \(ON\) | 0/1 | already on |
| `--variance-boost-strength` | **1** | 1-4 | 1=mild, 2=gentle, 3=medium, 4=aggressive |
| `--variance-octile` | **4** \(median\) | 1-8 | 8x8 block selectivity |
| `--variance-boost-curve` | 0 \(3 on PQ HDR\) | 0-3 | 0=default, 3=HDR PQ |
| `--qp-scale-compress-strength` | **1** | 0-8 | temporal GOP consistency \(max recommended: 3\) |
| `--auto-tiling` | **1** \(ON\) | 0/1 | automatic tiles per resolution |
| `--tile-rows` | 0 | 0-6 | log2 — overrides auto-tiling |
| `--tile-columns` | 0 | 0-4 | log2 — overrides auto-tiling |

### Input / Output / Misc

| Parameter | Default | Range | Notes |
| --- | --- | --- | --- |
| `-i` | — | any string | input path \(MKV/MP4/Y4M/YUV via bundled FFMS2\) |
| `-b` | — | any string | output path: `.mkv`, `.webm`, `.ivf` |
| `--hide-banner` | 0 | 0/1 | hide banner |
| `--progress` | 1 | 0-2 | 2=verbose |
| `--lp` | 0 \(auto\) | 0/6 | parallelism level |
| `--pin` | 0 \(no pin\) | 0-N cores | pin instance to N threads |
| `--asm` | max | 0-11, c-max | limit instruction set |
| `--low-memory` | 0 | 0/1 | cut RAM usage |
| `--zones` | Null | any string | `start,end,crf;...` for CRF per range |
| `--roi-map-file` | Null | any string | QP map for 64x64 blocks |

### Default changes vs mainline \(summary\)

These are the defaults Essential **changes** compared to mainline SVT-AV1:

- Forced 10-bit internal precision via HBD
- `--enable-dlf 2` \(mainline 1\)
- `--enable-variance-boost 1`, `--variance-boost-strength 1`, `--variance-octile 4` \(mainline all 0\)
- `--tf-strength 1` \(mainline 0\)
- `--luminance-qp-bias 10` \(mainline 0\)
- `--sharpness 1` \(mainline 0\)
- `--qp-scale-compress-strength 1` \(mainline 0\)
- `--enable-qm 1`, `--qm-min 2`, `--chroma-qm-min 4` \(mainline: qm off / qm-min 0 / chroma-qm-min 8\)
- `--scd 1` \(mainline off\)
- `--keyint -2`, `--min-keyint -1` \(mainline: often 0 / 0\)
- `--auto-tiling 1` \(mainline 0\)
- `--ac-bias 0.25` \(mainline 0\)
- `--speed slow` at ≤1080p \(mainline: fixed preset\)
- Temporal filtering disabled on keyframes \(no blur on scene cuts\)
- Chroma fix \(restoration mismatch from mainline v3\)
- HDR10+ / Dolby Vision / varboost PQ curve \(borrowed from SVT-AV1-HDR\)

> Practical takeaway: Essential is **already slower but more faithful than mainline out of the box**. Stacking PSY parameters is often redundant.

---

## 2. PSY/HDR-borrowed parameters \(NOT on by default\)

These **actually change** behavior compared to the Essential default:

- `--tx-bias 0–3` — transform-size bias. 2 = max sharpness on fine textures \(grain, film\). Essential default: 0.
- `--complex-hvs 0–1` — highest-complexity HVS psychovisual model. 1 = on. Default: 0.
- `--noise-adaptive-filtering 0–4` — 1 disables CDEF + Loop Restoration in high-noise areas \(preserves grain\). 2 is the Essential/mainline default \(filters behave per tune\). 0 disables completely.
- `--noise-norm-strength 0–4` — normalizes AC coefficients so fine detail isn't flattened. Default: 0.
- `--tune 0/1/2/3/4` — 0=VQ \(Visual Quality\), 1=PSNR \(default\), 2=SSIM, 3=IQ, 4=MS\_SSIM. Essential default stays **1 \(PSNR\)** — must be set explicitly.
- `--enable-alt-cdef 0–3` — alternative CDEF trade-offs \(2/3 = max CDEF quality, slower\).
- `--enable-alt-dlf 0–3` — alternative DLF trade-offs \(pair with `--enable-dlf 3` to force max level\).
- `--enable-tf 0–2` — 2 = adaptive; Essential also exposes `--enable-tf 3` for a more powerful temporal filter on all frames \(acts as built-in denoiser\). Adjust with `--tf-strength`.
- `--scd 0/1` — scene-change detection for intelligent keyframes \(Essential-specific, tuned high\).
- `--keyint -2 / -1 / 0 / N` — -2 = auto \(~5s\), -1/0 = only on scene change, N = multiple of 32+1 \(max 300 for HW compatibility\).
- `--min-keyint` — minimum gap between keyframes to avoid spam.
- `--zones A,B,CRF;C,D,CRF` — per-zone CRF \(CRF/CQP mode only\).
- `--auto-tiling 0/1` — automatic tiles per resolution \(improves decoding\).
- `--distortion-bias-preset 0–4` — Essential "band" preset auto-configuring high-fidelity params \(1 mild, 2 medium, 3 strong, 4 mimics SVT-AV1-HDR grain retention\).
- `--pin N` — pin the encoder instance to the first N CPU threads.
- `--low-memory` — cut RAM usage \(most effective in CRF/RA mode\).
- `--speed slower/slow/medium/fast/faster` — textual speed presets, resolution-dependent.
- `--quality higher/high/medium/low/lower` — quality presets.
- `--webm` — WebM output instead of IVF \(automatic metadata passthrough\).
- `--full-help` — full help.
- `--hide-banner` — hide banner.

---

## 3. Common mistakes / things to avoid

| Parameter | Why not to set it by hand |
| --- | --- |
| `--sharp-tx 0` | It's the Essential/mainline default. No-op. |
| `--ac-bias 0.25` | Already the Essential default. Useless *unless* you deviate (anime Ironclad Profile 1 uses 1.0). |
| `--qm-min 0 --qm-max 15` without `--enable-qm 1` | `--enable-qm` is already 1 by default in Essential. `qm-min 0` is *more aggressive than the Essential default* 2 — makes sense for anime line-art, larger files. Not a free win. |
| `--crf 30` if you don't intend to change it | Already the default (30). Fine to write as a "memo". |
| `--preset 4` if you don't change it | Already the `slow` default at ≤1080p (~preset 4). Fine to write for clarity. |
| `--luminance-qp-bias 0` | Essential default is **10**. Setting to 0 *worsens* live-action dark scenes but is **intentional for anime**. Choose by content type. |
| `--fast-decode 2` with `--tune 0/2` + `--complex-hvs 1` | Limits structure and PSY effectiveness. Keep only for hardware-decode compatibility needs. |
| Using the full Ironclad stack without a VapourSynth pre-pass | The stack is calibrated against a denoised/cleaned source. Running it on raw Crunchyroll/BD without the upstream dfttest+bm3d+mc_degrain chain will produce larger files with no quality benefit. |

---

## 4. References

- Repo: [https://github.com/nekotrix/SVT-AV1-Essential](https://github.com/nekotrix/SVT-AV1-Essential)
- Official builds \(Windows/Linux/macOS\): [https://github.com/nekotrix/SVT-AV1-Essential/releases](https://github.com/nekotrix/SVT-AV1-Essential/releases)
- Homebrew tap \(Linux/macOS, ffmpeg included\): [https://github.com/fraluc06/homebrew-ffmpeg-svt-av1-essential](https://github.com/fraluc06/homebrew-ffmpeg-svt-av1-essential)
- Auto-Boost-Essential: [https://github.com/nekotrix/auto-boost-algorithm/tree/main/Auto-Boost-Essential](https://github.com/nekotrix/auto-boost-algorithm/tree/main/Auto-Boost-Essential)
- HandBrake build with Essential: [https://github.com/nekotrix/HandBrake-SVT-AV1-Essential](https://github.com/nekotrix/HandBrake-SVT-AV1-Essential)
- SCD tuning test: [https://gist.github.com/nekotrix/a025a48448ce05c3af9bd162dda70f66](https://gist.github.com/nekotrix/a025a48448ce05c3af9bd162dda70f66)
- Auto-tiling test: [https://wiki.x266.mov/blog/svt-av1-fourth-deep-dive-p2\#tiles](https://wiki.x266.mov/blog/svt-av1-fourth-deep-dive-p2#tiles)
- Legal video sources for testing: [https://media.xiph.org/video/derf/](https://media.xiph.org/video/derf/)
- Real-world profiles source: nyaa.si release descriptions from `[Trix]` and `[Ironclad]` uploaders, all tagged `SVT-AV1-Essential v4.0.1-Essential`
