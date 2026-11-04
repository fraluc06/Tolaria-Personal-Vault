---
type: Note
related_to:
  - "[[video-encoding]]"
  - "[[svt-av1-essential-parameters]]"
url: https://github.com/nekotrix/SVT-AV1-Essential
_organized: true
---
# SVT-AV1 Essential \(nekotrix\) — encoding workflows

> Command lines for `SvtAv1EncApp`, from the single-flag one-liner to the Ironclad profile. Every flag used here is explained in [[svt-av1-essential-parameters]], which also lists the Essential defaults these commands rely on.
> Reference version: **v4.0.1-Essential**. Real-world profiles in the Ironclad section come from nyaa.si release descriptions by `[Trix]` \(nekotrix\) and `[Ironclad]`\_encoder, both verified to be using SVT-AV1-Essential v4.0.1.

---

## 1. Simple workflow — learning AV1 encoding

You do **not** need VapourSynth, ffmpeg, ROI maps, or 20-flag command lines to get small files with very good quality. Essential's defaults are already tuned for perceptual quality. The encoder has one main knob (CRF) and a few optional ones you can add as you learn.

The workflow below is a **learning ladder** — three levels, each adds one new idea. Start at Level 1, only move up when you're curious.

### Level 1 — the only knob that matters: CRF

```bash
SvtAv1EncApp -i input.mkv --crf 30 -b output.mkv
```

That's the entire job. Everything else is Essential defaults (10-bit, QM, variance boost, luma bias, scene-change detection, sharpness, deblocking — all on). The **only** thing you control is `--crf`:

| CRF | Result | When |
|---|---|---|
| `--crf 32-34` | small file, good quality | casual storage, phone, streaming re-encode |
| `--crf 30` (default) | transparent on most content | **start here** |
| `--crf 27-28` | archive-grade | source you care about |
| `--crf 24-25` | near-lossless, large file | rare/irreplaceable source only |

> How to pick: encode a 1-minute clip at `--crf 30`, look at it, look at output size. Too big? Raise to 32. Too soft? Lower to 28. Repeat. CRF is logarithmic-ish — each +3 CRF roughly halves the file size.

### Level 2 — match the encoder to your content (2 flags)

Once you're comfortable with CRF, add **two** flags that genuinely matter for content type:

```bash
# Anime / cel animation
SvtAv1EncApp -i input.mkv --crf 28 --tune 2 --film-grain 6 --adaptive-film-grain 1 -b output.mkv

# Film / live-action with grain
SvtAv1EncApp -i input.mkv --crf 30 --tune 0 --film-grain 4 --adaptive-film-grain 1 -b output.mkv

# Clean digital video (modern streaming, no grain)
SvtAv1EncApp -i input.mkv --crf 30 -b output.mkv
```

| Flag | What it does | Why it matters |
|---|---|---|
| `--tune 0` (VQ) / `2` (SSIM) | Optimizes encoder target. Default is `1` (PSNR — math accuracy). | For anime, SSIM preserves line geometry. For film, VQ (Visual Quality) is what your eye actually sees. |
| `--film-grain N --adaptive-film-grain 1` | After compression, synthesize grain back into flat areas. | Clean Crunchyroll streams get crushed to wax — this restores texture. N=4 light, N=8 visible, N=12 heavy. |

The `--film-grain` flag is the single biggest "this looks pro" upgrade for free. Use 4-8 for most content, 10-15 for very grainy film stock.

### Level 2.5 — cheap PSY upgrades (always worth taking, no extra compute)

These flags are **essentially free** (no measurable encode-time cost) but give a real perceptual-uplift over the Essential defaults. Add them once, forget about them:

```bash
# Film / live-action with grain — PSY-default workflow
SvtAv1EncApp -i input.mkv --crf 30 --tune 0 \
  --complex-hvs 1 --tx-bias 2 \
  --noise-adaptive-filtering 1 --enable-tf 2 \
  --film-grain 4 --adaptive-film-grain 1 \
  -b output.mkv

# Anime / cel animation — same flags + anime-specific tune + luma bias off
SvtAv1EncApp -i input.mkv --crf 28 --tune 2 \
  --complex-hvs 1 --tx-bias 2 \
  --noise-adaptive-filtering 1 --enable-tf 2 \
  --luminance-qp-bias 0 \
  --film-grain 6 --adaptive-film-grain 1 \
  -b output.mkv
```

Why each belongs here (and what to **avoid** wasting compute on):

| Add (free PSY) | Default | Why it's worth |
|---|---|---|
| `--tune 0 / 2` | 1 PSNR | Optimize for eyes instead of math. Single biggest perceptual free win. |
| `--complex-hvs 1` | 0 | Activates the highest-complexity psychovisual model. Allocates bits where your eye actually looks. ≈ free compute. |
| `--tx-bias 2` | 0 | Forces smaller transform blocks → keeps hard edges sharp instead of ringing/blur. Slight motion-search cost but tiny. |
| `--noise-adaptive-filtering 1` | 2 | Disables CDEF + Loop Restoration in high-noise areas. Cheap, preserves grain rather than pialla it. |
| `--enable-tf 2` | 1 | Adaptive temporal filter (instead of always-on). Avoids motion-blending on anime/film movement. Small RD change. |
| `--film-grain N --adaptive-film-grain 1` | 0 | Grain synthesis after compression. Zero encode-time cost, monotone-against-wax look. |
| `--luminance-qp-bias 0` (anime only) | 10 | Disable the film-tuned default that hurts anime flat darks. Free. **Remove for live-action!** |

| Skip (not worth the compute) | Default | Why skip |
|---|---|---|
| `--sharp-tx 0` | 0 | Already default. No-op. |
| `--ac-bias 0.25` | 0.25 | Already default. Useless unless deviating. |
| `--qm-min 0 --chroma-qm-min 0` | 2 / 4 | Larger files for a gain only provable on heavy cel anime. Essential defaults are already tuned. |
| `--enable-dlf 3` | 2 | 2x-3x slower at preset 4 for marginal gain. Only worth it if you drop to `--preset 3`. |
| `--enable-alt-cdef 1` / `--enable-alt-dlf 2` | 0 / 0 | Only meaningful at preset ≤ 3. At default preset 4 they barely move the needle. |
| `--fast-decode 2` | 0 | **Actively conflicts** with everything in the "add" table. For weak-hardware playback only. |
| `--tile-columns 1` | 0 (auto) | Forces a decode-time trade for compatibility with specific players. Skip for personal encodes. |
| `--preset 3` (silently slower) | 4 | Goes into Level 3 (next) — don't add it here, the encode becomes 2-3x longer for an 8-10% quality gain. |

### Level 3 — when you have patience: drop to preset 3

When Level 2.5 stops being enough and you don't mind 2-3x longer encodes, add a few slow flags:

```bash
SvtAv1EncApp -i input.mkv --crf 24 --preset 3 --tune 2 \
  --tx-bias 2 --complex-hvs 1 --enable-dg 1 --luminance-qp-bias 0 \
  --enable-alt-cdef 1 --enable-alt-dlf 2 --enable-dlf 3 --enable-tf 2 \
  --film-grain 6 --adaptive-film-grain 1 \
  -b output.mkv
```

| Adds | Cost | Why now |
|---|---|---|
| `--preset 3` | 2-3x encode time | Better motion search → sharper lines, fewer artifacts. The big slow knob. |
| `--enable-alt-cdef 1` | small | Alternative CDEF trade-off now pays off (line-edge fidelity). |
| `--enable-alt-dlf 2` + `--enable-dlf 3` | small-to-moderate | Most accurate deblocking. Now your preset can keep up with it. |
| `--enable-dg 1` | small | Dynamic GOP for abrupt scene cuts (anime). |

> Stop here. This is the "effort-to-quality" ceiling for personal encoding — ~90% of the pro encoders' (Ironclad) look. Anything more (the Ironclad section onwards) needs VapourSynth pre-filtering and ROI maps to produce real gains; running it "standalone" wastes compute.

### The decision tree — print this

```
Is the source anime?              Is the source grainy film?
        │                                  │
        ▼                                  ▼
   --tune 2                          --tune 0
   --luminance-qp-bias 0              --film-grain 8-12
   --film-grain 4-8
        │                                  │
        └──────────────┬───────────────────┘
                       ▼
              How much time do you have?
                       │
            ┌──────────┴───────────┐
            ▼                      ▼
        in a hurry              patience
   (just use --crf 30,       (--preset 3, add
    defaults do the rest)     --tx-bias 2 --complex-hvs 1
                             --enable-dg 1)
```

### How to actually learn (10 minutes)

1. **Pick a 1-minute clip** from your favorite source MKV.
2. **Run Level 1 at three CRFs**: `--crf 28`, `--crf 30`, `--crf 32`. Compare filesizes side-by-side. Pick the largest one you're happy with.
3. **Add `--tune` for your content** (anime=2, film=0). Compare against Level 1. Notice grain looks better.
4. **Add `--film-grain 4`**. Look at flat walls / skies in the encode. If they look like wax, bump to 6 or 8.
5. **Done.** Only escalate to Level 3 or the Ironclad profile if you have a source you genuinely care about and time to wait.

> Remember: a 20-flag command from a pro encoder's release page is tuned for *their* source, *their* pipeline, *their* player compatibility. Your source and constraints are different. Start with CRF + tune + film-grain and let Essential do the rest.

### "I'd use VapourSynth for pre-filtering, but I don't know how"

Pro encoders (Ironclad, Trix) run a VapourSynth pre-pass **before** SVT-AV1-Essential: typically `dfttest`/`bm3d` denoise → `f3kdb` deband → `hqdn3d` light denoise → FGS grain reinjection on top of a cleaned source. The encoder then sees a near-flat, low-noise input and packs it tight.

You can get **most of the way there without VapourSynth**, because Essential ships those steps as encoder flags. This is the "VapourSynth-equivalent pre-filter chain, but built into the encoder" command — most defaults, only the PSY/denoise flags that change behaviour:

```bash
# VapourSynth-style pre-filter (denoise + deband + grain synth) without VapourSynth
SvtAv1EncApp -i input.mkv --crf 30 --tune 0 \
  --enable-tf 3 --tf-strength 2 \
  --film-grain 8 --film-grain-denoise 1 --adaptive-film-grain 1 \
  --noise-norm-strength 1 --noise-adaptive-filtering 1 \
  --complex-hvs 1 --tx-bias 2 \
  -b output.mkv
```

What each line replaces from a real VS script:

| VS plugin / step | Essential flag | What it does here |
|---|---|---|
| `dfttest` / `bm3d` / `mc_degrain` \(spatio-temporal denoise\) | `--enable-tf 3 --tf-strength 2` | Stronger temporal filter on **all** frames \(Essential-specific `3` mode\). This is Essential's built-in denoiser. |
| `f3kdb` / `neo_f3kdb` \(deband\) | `--enable-tf 3` + `--noise-adaptive-filtering 1` | TF flattening kills banding; NAF=1 keeps CDEF/restoration **off** in high-noise areas so original grain survives. |
| `hqdn3d` \(light chroma denoise\) | `--film-grain-denoise 1` | Denoises flat areas **first**, then synthesises grain back on top. |
| FGS reinjection \(grain synthesis post-encode\) | `--film-grain 8 --adaptive-film-grain 1` | Grain synthesis, block-size adaptive. Zero encode-time cost. |
| Film-grain tables from VS muxer | `--film-grain 8` (above) | Same idea — synthesized, not carried. |
| AC / fine-detail retention tuning | `--noise-norm-strength 1` | Normalises AC coefficients so denoising doesn't flatten edges. |
| PSY model + sharp lines | `--complex-hvs 1 --tx-bias 2` | High-complexity HVS + small transform bias. Cheap, free quality on a denoised source. |
| `--tune 0` | VQ instead of PSNR | Optimise for eyes on cleaned film/live-action. |

Tuning knobs (the only two you'll likely touch):

| Flag | Default | Adjust to... |
|---|---|---|
| `--tf-strength` | 2 (here) | `1` if source is already clean; `3-4` for very noisy film/DVD. |
| `--film-grain` | 8 (here) | `4-6` modern digital, `10-15` heavy film stock / cel anime. `0` to disable grain synthesis entirely. |

> Anime? Swap `--tune 0` → `--tune 2` and add `--luminance-qp-bias 0`. Everything else stays identical.
> You **don't need** VapourSynth, vspipe, ffmpeg, or a script for this. The whole chain is one `SvtAv1EncApp` invocation. If you later want the last ~10% (ROI maps, per-scene CRF, true bm3d), *that* is when VapourSynth becomes worth learning — see the Ironclad section below.

---

## 2. Ironclad — the command string from nyaa (and how to adapt it)

The string below is **copy-pasted verbatim** from an Ironclad anime release on nyaa.si, tagged `SVT-AV1-Essential v4.0.1-Essential`:

```
--crf 10.0-30.0 --preset 3 --tune 2 --noise-norm-strength 1 --qp-scale-compress-strength 3
--ac-bias 0.25 --sharp-tx 0 --tx-bias 2 --complex-hvs 1 --noise-adaptive-filtering 1
--enable-alt-cdef 1 --enable-alt-dlf 2 --qm-min 0 --qm-max 15 --chroma-qm-min 0
--luminance-qp-bias 0 --enable-dlf 3 --enable-tf 2 --enable-dg 1
--tile-columns 1 --fast-decode 2 + ROI Maps
```

This is the most aggressive anime profile observed in the wild. Ironclad uses a team pipeline (VapourSynth pre-filter, ROI maps generated face-detection-side, FGS reinjection) — running this string **as-is** without that pipeline produces larger files with no real benefit.

### 2.1 Per-parameter breakdown — what each flag really does

| Flag | Value | Ironclad effect | Essential default | Verdict for adapting |
|---|---|---|---|---|
| `--crf` | 10-30 (range, per-scene) | Auto-Boost: low end for complex scenes, high end for flat | 30 (fixed) | **Adapt**: use a single `--crf 24` for anime, or `--crf 26` for a lighter file. The 10-30 range requires an Auto-Boost-style script — see the Auto-Boost-Essential link in [[svt-av1-essential-parameters]] |
| `--preset` | 3 | "slow" — major time penalty vs. default 4 | 4 | **Adapt**: keep `--preset 3` if you have patience; drop to `--preset 4` for ~2x faster with negligible loss on anime |
| `--tune` | 2 (SSIM) | Best for anime line-art | 1 (PSNR) | **Keep** — one of the few settings that truly matters for anime |
| `--noise-norm-strength` | 1 | Mild AC boost for fine texture | 0 | **Keep 1** (cheap, helps screen-tone) |
| `--qp-scale-compress-strength` | 3 | Max temporal consistency | 1 | **Keep 2-3** — prevents flicker on anime loops |
| `--ac-bias` | 0.25 |same as default | 0.25 | **Drop** — already Essential default (Ironclad Profile 1 uses 1.0) |
| `--sharp-tx` | 0 | no-op | 0 | **Drop** — pure noise in the command |
| `--tx-bias` | 2 | Sharp line edges | 0 | **Keep** — critical for anime line integrity |
| `--complex-hvs` | 1 | Maximum-complexity HVS model | 0 | **Keep** — true PSY gain |
| `--noise-adaptive-filtering` | 1 | Disable CDEF/restoration in noise | 2 | **Keep 1** if source has grain; drop for clean digital anime |
| `--enable-alt-cdef` | 1 | Alternative CDEF trade-off (fidelity over dering) | 0 | **Keep** — line-edge fidelity |
| `--enable-alt-dlf` | 2 | Alternative deblocking trade-off | 0 | **Keep** — pairs with `--enable-dlf 3` below |
| `--qm-min` | 0 | Aggressive luma QM | 2 | **Adapt**: use `0` for older cel anime (heavy line-work); keep `2` for modern digital anime |
| `--qm-max` | 15 | same as default | 15 | **Drop** — already default |
| `--chroma-qm-min` | 0 | Aggressive chroma QM | 4 | Same as above: `0` for cel, `4` for digital |
| `--luminance-qp-bias` | 0 | Disable luma-QP bias (anime-specific) | 10 | **Keep 0** for anime. For live-action, **remove this flag** — leaving Essential default of 10 is correct for film dark scenes |
| `--enable-dlf` | 3 | Maximum deblocking accuracy (slow) | 2 | **Adapt**: `3` at `--preset 3` is heavy. Use `3` if preset ≤ 3; otherwise stick with `2` |
| `--enable-tf` | 2 | Adaptive temporal filter (anti-blend) | 1 | **Keep** — safer than always-on for anime motion |
| `--enable-dg` | 1 | Dynamic GOP (anime cuts) | 0 | **Keep** — anime has abrupt scene changes |
| `--tile-columns` | 1 | force 2 columns (decode-time compat) | 0 (auto) | **Optional**: only needed if you target specific weak hardware. Drop if you don't |
| `--fast-decode` | 2 | Faster decode, limits structure | 0 | **Drop** unless you target aging hardware players. It conflicts with the PSY stack you're enabling |
| `+ ROI Maps` | external | face-detection QP maps | — | **Drop for personal encodes** — requires an upstream pipeline. Without ROI maps, expect ~30% larger files at the same perceptual quality |

### 2.2 The simplified Ironclad — anime, personal use

Strip the no-ops (`--sharp-tx 0`, `--qm-max 15`, `--ac-bias 0.25`) and the things you don't need without Ironclad's pipeline (`--fast-decode 2`, `+ ROI Maps`). Keep what actually changes behavior for anime. Pick one CRF value:

```bash
# Anime — Ironclad spirit, personal encoding (no VapourSynth, no ROI maps)
SvtAv1EncApp -i input.mkv --crf 24 --preset 3 --tune 2 \
  --noise-norm-strength 1 --noise-adaptive-filtering 1 \
  --qp-scale-compress-strength 3 \
  --tx-bias 2 --complex-hvs 1 \
  --enable-alt-cdef 1 --enable-alt-dlf 2 --enable-dlf 3 --enable-tf 2 \
  --enable-dg 1 \
  --qm-min 0 --chroma-qm-min 0 --luminance-qp-bias 0 \
  --film-grain 6 --adaptive-film-grain 1 \
  --color-primaries 1 --transfer-characteristics 1 --matrix-coefficients 1 \
  -b output.mkv
```

Notes:
- `--film-grain 6 --adaptive-film-grain 1` replaces what Ironclad gets from its separate FGS reinjection step in VapourSynth. Raise to 8-12 for cel anime with visible grain; keep at 4 for clean digital anime.
- `--color-primaries/transfer/matrix 1` = BT.709 metadata, prevents color washout on TVs/players (Ironclad gets this from their VapourSynth muxer; pure encoder needs it explicit).
- No `--tile-columns` / `--fast-decode` — drop both unless you specifically target weak hardware.
- For modern digital anime only (Crunchyroll etc.), you can also drop `--qm-min 0 --chroma-qm-min 0` — keep Essential defaults (2 / 4) for smaller files. The aggressive QM is for cel anime / heavy line-work.

### 2.3 Sanity tier — "I want Ironclad quality, not the complexity"

If you want the Ironclad look without 15 flags, the only settings that really matter are:

```bash
SvtAv1EncApp -i input.mkv --crf 24 --tune 2 \
  --tx-bias 2 --complex-hvs 1 \
  --enable-dg 1 --luminance-qp-bias 0 \
  --film-grain 6 --adaptive-film-grain 1 \
  -b output.mkv
```

Six flags. The other 14 in the original Ironclad string are either already Essential defaults or only justified by their upstream pipeline. This gets you ~85% of the Ironclad look, single command, no external dependencies.

---

## 3. Quality verification (metrics)

To compare encode vs. source locally:

- **SSIMULACRA2** \(recommended by nekotrix\): [cloudinary/ssimulacra2](https://github.com/cloudinary/ssimulacra2)
- **Butteraugli**: [google/butteraugli](https://github.com/google/butteraugli)
- Universal CPU implementation: [vapoursynth-zip](https://github.com/dnjulek/vapoursynth-zip)
- GPU implementation: [Vship](https://codeberg.org/Line-fr/Vship)

Avoid PSNR/SSIM/vanilla VMAF as a single metric for perceptual quality.
