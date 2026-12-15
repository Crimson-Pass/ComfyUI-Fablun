# ComfyUI-Fablun

**BYOK Direct API Nodes for ComfyUI — Save 12–18× with Zero Comfy Credits Markup.**

Official ComfyUI custom nodes for [Fablun](https://fablun.com/?utm_source=github&utm_medium=plugin&utm_campaign=comfyui) — bring your own API key (`FABLUN_API_KEY`) for direct pay-as-you-go pricing on **H3 Pro Object & Character Video Swap (`$0.025/s` · `$0.125/5s`)** plus **19+ frontier video & image models** (**H3 Max, MAGI-2, Seedance 2.5, Kling 4.0, Veo 3.1, FLUX 3, GPT Image 2, Nano Banana Pro**).

| Comparison | Fablun BYOK (`ComfyUI-Fablun`) | Comfy Partner Nodes | fal.ai Recast |
| :--- | :--- | :--- | :--- |
| **5s Video Object / Character Swap** | **`$0.125` (480p) / `$0.26` (720p)** | Partner Credits markup | `$1.50 – $2.25` (12–18× more) |
| **Platform Credit Markup** | **0% (Direct BYOK)** | Platform fee on credits | Per-vendor billing |
| **Failed / Cancelled Job Policy** | **100% Automatic Refund** | Varies | Varies |
| **Multi-Model Coverage** | **1 Key → 19+ Video & Image Models** | Locked per node credit pool | Fragmented endpoints |

> **Get your BYOK API Key:** Sign in at [fablun.com/console#keys](https://fablun.com/console?utm_source=github&utm_medium=plugin&utm_campaign=comfyui#keys) and top up pay-as-you-go USD at [fablun.com/console#billing](https://fablun.com/console?utm_source=github&utm_medium=plugin&utm_campaign=comfyui#billing) — no monthly subscription, balances never expire, and cancelled or failed tasks auto-refund 100%.

---

## Included Nodes (5)

| Node | Display Name | What It Does |
| :--- | :--- | :--- |
| `FablunH3ProSwap` | **Fablun H3 Pro Swap (Object / Character)** | Swap products or characters inside real MP4 clips (or wired `video_frames` tensors) using 1–4 reference images while locking hand grip, motion, lighting, and audio (`$0.025/s`). |
| `FablunVideoGenerate` | **Fablun Video Generate** | Text-to-Video, Image-to-Video, and First/Last-Frame transitions across `h3-pro`, `h3-max`, `h3-max-turbo`, `magi-2`, `seedance-2.5`, `kling-4.0`, `veo-3.1`, and more. |
| `FablunImageGenerate` | **Fablun Image Generate** | Image generation and editing across `h3-image`, `flux-3`, `gpt-image-2`, `nano-banana-pro`, `seedream-5.5`, and `kling-image-4.0`. |
| `FablunExtractLastFrame` | **Fablun Extract Video Frame** | Extract the last or first frame from an MP4 as a ComfyUI `IMAGE` tensor for multi-shot relay workflows and native `PreviewImage` verification. |
| `FablunQuoteModel` | **Fablun Quote Model (USD)** | Zero-cost live USD price estimate before running batch workflows. |

### Built for Heavy Production Workflows
- **Native ComfyUI Progress Bar & Instant Cancel-to-Refund:** Long video renders (25s–120s) stream live progress into ComfyUI's progress bar. Clicking **Cancel** interrupts cleanly and sends a cancel request to Fablun for instant 100% auto-refund.
- **Transient Network Resilience:** Automatic retry with exponential backoff on `429`/`502`/`503`/`504` and transient polling blips, plus SHA-256 upload deduplication so prompt iterations never re-upload the same reference MP4.
- **Flexible Video Inputs:** `FablunH3ProSwap` accepts local MP4 files in `input/` or `output/fablun/`, public `https://` MP4 URLs, OR a wired `IMAGE` frame sequence (`video_frames`, e.g. from `VHS_LoadVideo`).

---

## Ready-to-Run Production Workflows (`workflows/`)

Zero third-party custom node dependencies — every workflow uses only **ComfyUI core nodes + `ComfyUI-Fablun`** and works out of the box on local ComfyUI, ComfyWorkflows, OpenArt, and RunningHub:

1. **[`workflows/01_ecommerce_product_swap.json`](./workflows/01_ecommerce_product_swap.json)** — **1-Click E-Commerce Product Swap (`$0.125/5s`)**: Drop 1 real hand-held video + 1 SKU image → locks hands, lighting, and camera motion → renders swapped MP4 + frame preview.
2. **[`workflows/02_character_swap_lock_motion.json`](./workflows/02_character_swap_lock_motion.json)** — **Motion-Locked Character Swap (`$0.125/5s`)**: Drop a reference dance/UGC clip + character sheet → replaces the performer while locking choreography, framing, and audio.
3. **[`workflows/03_multi_shot_relay_story.json`](./workflows/03_multi_shot_relay_story.json)** — **3-Shot Continuous Story Relay (15s Film)**: Shot 1 → `FablunExtractLastFrame` → Shot 2 → `FablunExtractLastFrame` → Shot 3 across H3 Pro & H3 Max Turbo with zero jump cuts.

Publishing to **RunningHub AI Apps**, **Comfy Registry**, **OpenArt**, or **ComfyWorkflows**? See [`RUNNINGHUB_LAUNCH_GUIDE.md`](./RUNNINGHUB_LAUNCH_GUIDE.md).

---

## Installation

### Option 1: ComfyUI Manager / Comfy Registry (Recommended)
1. Open **ComfyUI Manager → Custom Nodes Manager**.
2. Search for **`Fablun AI Video & Image`** (`PublisherId: fablun`) and click **Install**.
3. Restart ComfyUI.

### Option 2: Manual Install
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/Crimson-Pass/ComfyUI-Fablun.git
cd ComfyUI-Fablun
pip install -r requirements.txt
```

### Configure Your BYOK Key
Set `FABLUN_API_KEY` once in your environment so exported workflows never contain secrets:
```bash
export FABLUN_API_KEY="sk-fablun-..."
```
Or paste your key directly into any node's `api_key` input (ideal for cloud runners like RunningHub).

---

## Security & File Path Confinement
- **Official API Host Only:** All API requests and `Bearer` tokens are pinned strictly to `https://fablun.com` (no workflow-controllable `base_url` input, redirects refused). Result media downloads are restricted to HTTPS on approved Fablun/storage hosts, including after redirects, with `Authorization` stripped before third-party storage redirects.
- **Confined Output Directory:** Generated MP4s, PNGs, and extracted frames are written strictly inside ComfyUI's `output/fablun/` folder (symlink and path-traversal protected).
- **Confined Local Video Inputs:** Local `video_path` inputs are restricted to regular files inside ComfyUI's `input/` or `output/fablun/` directories (`FablunH3ProSwap` also accepts `https://` URLs and `video_frames` tensors).

## License
MIT
