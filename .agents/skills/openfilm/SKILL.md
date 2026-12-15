---
name: openfilm
description: Build transparent-alpha motion graphics, cinema subtitles, highlighted punchlines, and brand/game title cards (film.html / window.film + `openfilm render --alpha`) to composite onto native 60fps FFmpeg-stitched video clips. NEVER put `<video>` elements inside OpenFilm to re-record Jimeng/Seedance/live-action MP4 footage (headless Chromium capture drops 60fps to choppy 30fps) — always keep raw video in FFmpeg and use OpenFilm strictly for the transparent overlay layer.
---

# OpenFilm（透明通道字幕 / 金句 / 品牌落版包装层）

> **核心架构（已实测跑通 · 兼顾 60fps 丝滑与网页级精致排版）**：
> - **严禁在 `film.html` 里放 `<video>` 标签用 OpenFilm 重录即梦/AI 原片**（无头浏览器逐帧 seek 截屏会把 60fps 原片降帧并造成一卡一卡）。
> - **正确分工（视频与包装解耦）**：
>   1. **底片层（FFmpeg 原生保真）**：保持即梦原片**原生分辨率（如 `1280×720` 原生 720p，不无意义硬拉）+ 原生 `60fps`**，用 FFmpeg 高频抽帧裁掉段尾凝固/段首静止废帧，微跳接缝加 `xfade`（`0.15s–0.25s`）+ `acrossfade` 拼成 `base_60fps.mp4`。
>   2. **包装层（OpenFilm `--alpha` 透明层）**：`film.html` 设 `html, body { background: transparent; }`，**画布宽高严格对齐底片原生分辨率**（如 `1280×720`），只渲染无底框电影字幕、金句高亮、卖点胶囊与品牌/游戏 Title Card，导出透明通道 `.mov`：
>      ```powershell
>      openfilm render --alpha --fps 30 --out overlay_alpha.mov   # 落版动效需极致顺滑可改 --fps 60
>      ```
>   3. **终合成（FFmpeg 硬叠 + 响度标准化）**：
>      ```powershell
>      ffmpeg -y -i base_60fps.mp4 -i overlay_alpha.mov `
>        -filter_complex "[0:v][1:v]overlay=0:0:shortest=1,fps=60,format=yuv420p[v];[0:a]loudnorm=I=-14:TP=-1.5:LRA=11[a]" `
>        -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset fast -c:a aac -b:a 192k final_60fps.mp4
>      ```

Run `npx -y openfilm@latest` and follow what it prints: how to work with the person here, and OpenFilm's own skills,
each in a line (how a film is made, its media, its canvas). Read the one a task needs before you start it, and run it
again whenever you need the list.
