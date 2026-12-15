---
name: aqidatiy-video
description: AQIDATIY (عقيدتي) Islamic explainer video from the user's Uzbek text — voiceover, velvet-style scenes, 1.15x speed, split into 3 Reels with "Давоми бор" plus a full version. Use whenever the user asks for a video from a translated text.
---

# aqidatiy-video

Always work token-light: short replies in Uzbek Cyrillic, no long explanations, no re-reading files, batch commands.

## Pipeline
1. **Voice**: ElevenLabs `eleven_v4`, voice `9TwIsobDB8LwfbmaVTlt` (Farruh), `[calm]` + paragraphs joined by ` [pause] `.
   - Arabic phrases are **not spoken**: voice only the Uzbek translation.
   - Download via `fallback_download_url` (storage.googleapis.com) from `creative_get_flow_run_status`; elevenlabsusercontent.com is blocked.
2. **Timing**: `ffmpeg silencedetect` (-38dB, d=0.35), then DP-align pauses to paragraph boundaries by character share.
3. **Scenes** (1080×1920, aqidatiy-velvet-style): cream velvet bg, faceless characters, velvet blocks with gold stitching, keyword titles; one scene per paragraph, elements appear in sync.
   - Arabic phrases from the text **are shown on screen** in Arabic script (AmiriQuran) with translation.
4. **Render**: Playwright frames at 15 fps → x264 30 fps + audio.

## Delivery (default, every time)
- Speed **1.15×** (`setpts=PTS/1.15`, `atempo=1.15`).
- **Full version** of the fast video (`*_tuliq_tez.mp4`).
- **3 parts**, each < 3 min, cut **only where a sentence ends** (at a pause between paragraphs, never mid-sentence).
  - Top badge `1/3 · ҚИСМ`, `2/3 · ҚИСМ`, `3/3 · ҚИСМ`.
  - Parts 1–2: last 3 s show velvet card «ДАВОМИ БОР…» + «▶ N-қисмни кўринг».
  - Part 3: fade out.
- Send files with SendUserFile, commit to `videos/` and push.
