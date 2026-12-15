# Fablun ComfyUI Ecosystem & RunningHub AI Apps Launch Guide (15-Minute Playbook)

This guide turns the 3 ready-to-run workflows in `workflows/` into live, high-converting distribution funnels across **Comfy Registry (ComfyUI-Manager)**, **RunningHub AI Apps**, **OpenArt**, and **ComfyWorkflows**.

> **Positioning Core (Why Creators Switch):** Comfy Partner Nodes lock heavy users into Comfy Credits markups, while fal Recast charges `$1.50–$2.25` per 5s swap. `ComfyUI-Fablun` is **100% BYOK (Bring Your Own Key)** directly to `fablun.com` — **$0.025/s (`$0.125/5s` at 480p)** with **0% Comfy Credits markup** and **100% auto-refund on failed/cancelled runs**.

---

## Part 1: Publish `ComfyUI-Fablun` to Comfy Registry (5 Minutes)

Once published on `registry.comfy.org`, users can install `ComfyUI-Fablun` in 1 click directly inside **ComfyUI-Manager** and cloud platforms (including RunningHub's custom node sync).

1. **Create Publisher & API Key:**
   - Sign in at [https://registry.comfy.org](https://registry.comfy.org) with GitHub.
   - Verify your Publisher ID is **`fablun`** (matches `[tool.comfy] PublisherId = "fablun"` in `pyproject.toml`).
   - Go to **Publisher Settings → API Keys → Create Key** and copy the token.
2. **Add GitHub Repository Secret:**
   - In `Crimson-Pass/ComfyUI-Fablun` → **Settings → Secrets and variables → Actions**, create repository secret **`REGISTRY_ACCESS_TOKEN`**.
3. **Trigger Automatic Publish:**
   - Push `main` (already bumps `pyproject.toml` to `0.2.0`), OR open **Actions → Publish to Comfy Registry → Run workflow**.
   - `.github/workflows/publish.yml` runs `pytest -v` first, then publishes via `Comfy-Org/publish-node-action@v1`.
4. **Verify:** Check `https://registry.comfy.org/publishers/fablun/nodes/ComfyUI-Fablun` and search `Fablun` in ComfyUI-Manager.

---

## Part 2: Launch the 3 Workflows as RunningHub AI Apps (10 Minutes)

### Platform Prerequisites on RunningHub
1. Confirm `ComfyUI-Fablun` is available in RunningHub's workspace custom nodes (auto-pulled from Comfy Registry / GitHub URL `https://github.com/Crimson-Pass/ComfyUI-Fablun`).
2. Import each JSON from `workflows/` into RunningHub's ComfyUI editor.
3. **Mandatory RunningHub Gate:** Run each workflow **once successfully** with your own test key and a clean sample clip/image (clear the `api_key` field before final save, OR expose `api_key` as a required user input so every user brings their own Fablun key!).
4. Click **Publish as AI App**, expose only the clean high-conversion parameters mapped below, attach a 5-second before/after comparison preview video/GIF, and publish!

> **Optional Video Upload Enhancement on RunningHub:** If RunningHub's AI App form prefers a native file-upload video widget over typing a URL/filename, drop a `VHS_LoadVideo` (VideoHelperSuite) node into the workspace and connect its `IMAGE` output directly to `FablunH3ProSwap.video_frames` (leaving `video_path` empty). `FablunH3ProSwap` automatically encodes and uploads the frames to Fablun!

---

### App #1: E-Commerce 1-Click Product Swap (`workflows/01_ecommerce_product_swap.json`)

- **EN Title:** `E-Commerce Product Video Swap — Lock Hands & Lighting ($0.125/5s BYOK)`
- **CN Title:** `电商爆款视频一键换商品｜锁手部光影动作（Fablun H3 Pro · $0.125/条）`
- **EN Hook / Summary:**
  > Turn 1 winning real-life product demo video into unlimited SKU ads. Fablun H3 Pro locks finger grip, camera movement, reflections, and audio while swapping any product image into the clip at **$0.025/s ($0.125 per 5s)** — 12–18× cheaper than fal Recast, zero Comfy Credits markup.
- **CN Hook / Summary:**
  > 1 条爆款实拍带货视频，批量替换 20+ 商品 SKU！Fablun H3 Pro 精准锁定原视频手部遮挡、镜头运镜、高光反射与原声。自带 API Key 直连仅 **$0.025/秒（5 秒 $0.125 ≈ ¥0.9）**，比 fal Recast 便宜 12–18 倍，失败自动全额退费。
- **Recommended RunningHub Exposed UI Controls:**

| UI Field Label (EN / CN) | Node ID & Widget | Default / Example | Required |
| :--- | :--- | :--- | :--- |
| **Product SKU Photo / 新商品图** | Node `2` (`LoadImage`) → `image` | Upload PNG/JPG | Yes |
| **Source Video URL or File / 原视频链接或文件** | Node `4` (`FablunH3ProSwap`) → `video_path` *(or `VHS_LoadVideo` → `video_frames`)* | `https://...` or uploaded clip | Yes |
| **Target Object / 要替换的原物体** | Node `4` → `target` | `handheld bottle` | Yes |
| **Swap Prompt / 换品提示词** | Node `4` → `prompt` | `Replace the handheld bottle with <Picture 1>, strictly preserving natural hand grip, finger occlusion, specular highlights, camera motion, and studio lighting.` | Optional |
| **Resolution / 分辨率** | Node `4` → `resolution` | `480p` (`$0.125/5s`) / `720p` (`$0.26/5s`) | Yes |
| **Aspect Ratio / 画面比例** | Node `4` → `ratio` | `9:16` (TikTok/Reels) / `16:9` | Yes |
| **Fablun API Key (BYOK)** | Node `4` → `api_key` | Get key: `https://fablun.com/console#keys?ref=runninghub-ecom` | Yes |

- **Output Displayed:** Node `4` (`video_path` MP4 download) + Node `6`/`7` (verification frame preview).

---

### App #2: Viral Character Swap — Lock Motion & Audio (`workflows/02_character_swap_lock_motion.json`)

- **EN Title:** `Viral Character Video Swap — Lock Exact Choreography & Audio (BYOK $0.125/5s)`
- **CN Title:** `爆款视频一键换主角｜锁定原动作运镜音效（Fablun H3 Pro · BYOK 直连）`
- **EN Hook / Summary:**
  > Recast any trending dance, UGC hook, or commercial clip with your brand mascot or AI influencer in 1 click. Locks exact body choreography, camera motion, lighting, and audio at **$0.025/s ($0.125/5s)** — 12–18× cheaper than fal Recast with zero platform credit markup.
- **CN Hook / Summary:**
  > 把任意爆款舞蹈、口播或广告视频中的人物一键替换为你的品牌 IP / 虚拟达人，完整保留原片动作节奏、镜头语言、布光和音频。BYOK 直连 Fablun API 仅 **$0.125 / 5 秒**，无需额外购买平台高价算力包。
- **Recommended RunningHub Exposed UI Controls:**

| UI Field Label (EN / CN) | Node ID & Widget | Default / Example | Required |
| :--- | :--- | :--- | :--- |
| **Character Image / 角色参考图** | Node `2` (`LoadImage`) → `image` | Front portrait / character sheet | Yes |
| **Reference Video / 参考动作视频** | Node `4` (`FablunH3ProSwap`) → `video_path` *(or `video_frames`)* | `reference-motion.mp4` or `https://` URL | Yes |
| **Resolution / 分辨率** | Node `4` → `resolution` | `480p` (`$0.125/5s`) or `720p` (`$0.26/5s`) | Yes |
| **Duration / 时长** | Node `4` → `duration` | `5` / `10` / `12` seconds | Yes |
| **Aspect Ratio / 画面比例** | Node `4` → `ratio` | `9:16` / `16:9` / `adaptive` | Yes |
| **Fablun API Key (BYOK)** | Node `4` → `api_key` | Get key: `https://fablun.com/console#keys?ref=runninghub-char` | Yes |

- **Output Displayed:** Node `4` (`video_path` MP4) + Node `6` (opening frame check) + Node `8` (ending frame check).

---

### App #3: 3-Shot Seamless Multi-Model Story Relay (`workflows/03_multi_shot_relay_story.json`)

- **EN Title:** `3-Shot Continuous AI Commercial Relay (15s Story · One BYOK Key)`
- **CN Title:** `三镜头尾帧接力 AI 连续短片（15 秒无缝转场 · 单 Key 调全模型）`
- **EN Hook / Summary:**
  > Generate a cohesive 15-second commercial with zero jump cuts. Shot 1 renders an establishing scene → `FablunExtractLastFrame` locks the exact tail frame into Shot 2 → relays into Shot 3 across H3 Pro, H3 Max Turbo, MAGI-2, Kling 4.0, Seedance 2.5, or Veo 3.1 under one BYOK key.
- **CN Hook / Summary:**
  > 告别 AI 短片跳帧断层！通过 `FablunExtractLastFrame` 自动截取上一镜尾帧无缝接力下一镜首帧，一条工作流串联 3 个 5 秒连续镜头（共 15 秒），一个 BYOK Key 自由混搭 H3 Pro / H3 Max Turbo / MAGI-2 / Seedance 2.5 / Kling 4.0 / Veo 3.1。
- **Recommended RunningHub Exposed UI Controls:**

| UI Field Label (EN / CN) | Node ID & Widget | Default / Example | Required |
| :--- | :--- | :--- | :--- |
| **Shot 1 Prompt / 镜头 1 提示词** | Node `3` (`FablunVideoGenerate`) → `prompt` | Establishing terrace scene | Yes |
| **Shot 2 Prompt / 镜头 2 提示词** | Node `6` (`FablunVideoGenerate`) → `prompt` | Seamless macro orbit | Yes |
| **Shot 3 Prompt / 镜头 3 提示词** | Node `9` (`FablunVideoGenerate`) → `prompt` | Hero commercial finale | Yes |
| **Shot 3 Finale Model / 尾镜大模型** | Node `9` → `model` | `h3-max-turbo` / `magi-2` / `kling-4.0` / `veo-3.1` | Optional |
| **Fablun API Key (BYOK)** | Nodes `3, 6, 9` → `api_key` *(or workspace env `FABLUN_API_KEY`)* | Get key: `https://fablun.com/console#keys?ref=runninghub-story` | Yes |

---

## Part 3: Cross-Post to OpenArt & ComfyWorkflows (5 Minutes)

1. **Upload the Exact Same 3 JSON Files** (`workflows/01_*.json`, `02_*.json`, `03_*.json`) to:
   - [https://openart.ai/workflows](https://openart.ai/workflows)
   - [https://comfyworkflows.com](https://comfyworkflows.com)
2. **High-Intent Tags to Use Everywhere:**
   `video-object-swap`, `character-swap`, `ecommerce-video`, `ugc-ads`, `byok-api`, `h3-pro`, `multi-shot-video`, `video-to-video`, `fal-alternative`, `kling`, `veo`, `seedance`
3. **Attribution Links (Track Conversions by Channel):**
   - RunningHub: `https://fablun.com/console#keys?ref=runninghub`
   - OpenArt: `https://fablun.com/console#keys?ref=openart`
   - ComfyWorkflows: `https://fablun.com/console#keys?ref=comfyworkflows`
   - Comfy Registry: `https://fablun.com/console#keys?ref=comfy-registry`
4. **Cover Media Rule (3-Second Visual Proof):** Always attach a side-by-side split-screen GIF/MP4 (Original video on left → Swapped SKU/Character on right, labeled **`$0.125 / 5s · 25s Render`**) rather than a screenshot of the node graph alone.
