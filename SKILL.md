---
name: kie-ai
description: >
  Generate images, videos, and audio using Kie.ai's unified AI API platform (80+ models).
  Use when: (1) generating images from text or editing images (Nano Banana 2, Imagen 4, Flux Kontext,
  4o Image, Seedream, Grok Imagine, Qwen, Ideogram, Flux-2, GPT Image 1.5, Z-Image),
  (2) generating videos from text/images (Kling 3.0, Sora 2, Veo 3.1, Runway Gen-4, Wan 2.6,
  Hailuo, Bytedance Seedance), (3) upscaling images/videos (Topaz, Recraft),
  (4) generating music/audio (Suno V4, ElevenLabs TTS/SFX), (5) removing backgrounds,
  (6) any task involving "kie", "kie.ai", "genera immagine", "genera video", "crea immagine",
  "crea video", "text to image", "text to video", "image to video", or model names like
  "nano banana", "imagen", "flux", "kling", "sora", "veo", "runway", "seedream", "wan",
  "hailuo", "midjourney", "suno", "elevenlabs".
  Triggers on: /kie, /generate-image, /generate-video, /kie-setup.
---

# Kie.ai — AI Image, Video & Audio Generation

## Setup (First-Time)

If no API key is configured, run setup before any generation:

```bash
bash scripts/setup_api_key.sh
```

Stores key securely in macOS Keychain (or `~/.config/kie-ai/config` on Linux).
Get your key at: https://kie.ai/api-key

Check remaining credits:

```bash
bash scripts/kie_api.sh credits
```

## Quick Reference

- **Full model catalog with parameters**: Read [references/models-catalog.md](references/models-catalog.md)
- **API helper script**: `scripts/kie_api.sh` (handles auth, create, poll, download)
- **Base URL**: `https://api.kie.ai`
- **Auth**: `Authorization: Bearer <KEY>` (key retrieved automatically by scripts)
- **Docs**: https://docs.kie.ai

## How It Works

All Kie.ai APIs are **asynchronous**:
1. **Create task** → get `taskId`
2. **Poll status** until `success` or `fail`
3. **Download** the generated file (URLs valid 14 days, direct downloads 20 min)

## Two API Patterns

### Market Unified (most models)
- Create: `POST /api/v1/jobs/createTask` with `{"model":"<model-id>","input":{...}}`
- Poll: `GET /api/v1/jobs/recordInfo?taskId=<id>`
- States: `waiting` → `queuing` → `generating` → `success` / `fail`

### Dedicated Endpoints (Runway, Veo3, 4o Image, Flux Kontext)
- Each has its own create/poll/download paths
- Poll uses `successFlag`: 0=generating, 1=success, 2/3=failed

## Generation Workflow

### Step 1: Ask user what to generate

Present model options based on the task:

**For images**, recommend in order:
1. **Nano Banana 2** (`nano-banana-2`) — Best all-round, 4K, Google Search grounding, 14 ref images
2. **Imagen 4** (`google/imagen4`) — Google's latest, negative prompts
3. **Flux Kontext** (dedicated endpoint) — Pro/Max tiers, great for editing
4. **4o Image** (dedicated endpoint) — GPT-4o powered, mask editing
5. **Seedream 5.0 Lite** — ByteDance reasoning model, up to 6 images per request
6. **Flux-2**, **Grok Imagine**, **Qwen**, **Ideogram**, **GPT Image 1.5**

**For videos**, recommend in order:
1. **Kling 3.0** (`kling-3.0/video`) — Multi-shot, audio, 3-15s, elements
2. **Veo 3.1** (dedicated) — Google, Quality/Fast modes, 1080p/4K
3. **Sora 2** (`sora-2-text-to-video`) — OpenAI, characters, storyboard
4. **Runway Gen-4** (dedicated) — 720p/1080p, 5-10s
5. **Wan 2.6** (`wan/2-6-*`) — Alibaba, Flash variants, audio
6. **Hailuo**, **Bytedance Seedance**

**For audio**: Suno V4 (music), ElevenLabs (TTS, SFX, dialogue)
**For upscale**: Topaz (image/video), Recraft (background removal, upscale)

### Step 2: Collect parameters

After user picks a model, ask for model-specific settings.
Read [references/models-catalog.md](references/models-catalog.md) for the exact parameters of the chosen model.

Common parameters across models:
- `prompt` (always required for generation)
- `aspect_ratio` / `size` (varies per model)
- `callBackUrl` (optional, omit for polling)
- Image/video URLs for edit/I2V modes

### Step 3: Execute

Use the helper script:

```bash
# Market models (most models)
bash scripts/kie_api.sh create-market '{
  "model": "nano-banana-2",
  "input": {
    "prompt": "A futuristic cityscape at sunset",
    "aspect_ratio": "16:9",
    "resolution": "2K"
  }
}'

# Dedicated models (Runway, Veo3, 4o Image, Flux Kontext)
bash scripts/kie_api.sh create "/api/v1/veo/generate" '{
  "prompt": "A cat exploring a magical forest",
  "model": "veo3_fast",
  "aspect_ratio": "16:9"
}'
```

### Step 4: Poll and download

```bash
# Market models
bash scripts/kie_api.sh poll-market "task_12345" 60 10

# Dedicated models
bash scripts/kie_api.sh poll "/api/v1/veo/record-info" "veo_task_abc" 60 10

# Download result
bash scripts/kie_api.sh download "https://tempfile..." "./output.png"
```

### Step 5: Present result

Show the user the download URL or local file path. If multiple URLs, list them all.

## Rate Limits

- Max 20 new requests per 10 seconds
- ~100 concurrent tasks
- HTTP 429 = rate limited, wait and retry

## Error Handling

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Task created (NOT completed) | Poll for result |
| 401 | Invalid API key | Re-run setup |
| 402 | Insufficient credits | Top up at kie.ai |
| 422 | Invalid parameters | Check model docs |
| 429 | Rate limited | Wait and retry |
| 451 | Image fetch failed | Check image URL |
| 455 | Service maintenance | Wait |
| 500 | Server error | Retry |
| 501 | Generation failed | Retry with different params |

## File Upload (when user has local files)

```bash
# Upload local file
bash scripts/kie_api.sh upload-stream "/path/to/image.png"

# Upload from URL
bash scripts/kie_api.sh upload-url "https://example.com/image.png"
```

Upload response contains `fileUrl` to use as input. Files expire in 3 days.

## Pricing Reference (credits)

| Category | Range | Examples |
|----------|-------|---------|
| Image | 5-18 cr | Seedream 5.5cr, Nano Banana 8-18cr |
| Video | 20-500 cr/s | Kling 20-40cr/s, Sora 30-35cr |
| Audio | Varies | Per model |
| LLM | Per token | 100cr/1M input tokens |

Check credits: `bash scripts/kie_api.sh credits`
