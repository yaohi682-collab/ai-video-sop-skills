---
name: pyjianyingdraft
description: 生成 1080P/4K/720P 60fps 剪映专业版 (JianYing Pro) 原生硬解时间轴草稿的后期 Skill（基于 GuanYixuan/pyJianYingDraft v0.3.1+）。当用户需要进剪映客户端手动微调、开剪映会员 AI 超清或生成剪映草稿时触发；若只需直出丝滑 60fps 精致字幕成片，默认走 FFmpeg 原生底片 + OpenFilm --alpha 透明包装层合成。
---

# pyJianYingDraft 剪映 60fps 原生剪辑自动化 Skill

基于开源库 [`GuanYixuan/pyJianYingDraft`](https://github.com/GuanYixuan/pyJianYingDraft)（本机已装 `0.3.1`）与本机 `ffmpeg/ffprobe`，直接向剪映草稿目录生成 **60fps 原生硬解多轨工程**，彻底避免无头浏览器截屏类工具（如 OpenFilm）造成的 30fps 降帧与掉帧卡顿。

## 1. 本机环境与硬性红线

- **本机剪映草稿目录**：`<JIANYING_DRAFTS_DIR>`（通过 `draft.DraftFolder(r"<JIANYING_DRAFTS_DIR>")` 读写，Windows 默认如 `E:\JianyingPro Drafts` 或剪映设置中的草稿路径）。
- **严禁用二次转码废片当源素材**：必须直接读取**即梦画布 CLI（`resource download`）或视频 API 原始下载的无损 MP4**；若此前被 OpenFilm 等工具重编成 30fps 卡顿片，必须重新拉取原片再进时间轴。
- **版本说明**：生成全新草稿支持剪映 `5.9`～`10.8`；`JianyingController` 自动点击导出仅支持 `6.x` 及以下（`7.x+` 在剪映内手动一键导出，顺带可勾会员超分/补帧）。若用户需在聊天里立刻看合成预览片，用本机 `ffmpeg` 按原片原生帧率（如 `60fps`）直出，**严禁调 OpenFilm 导出视频片段**。

## 2. 防卡顿与丝滑过渡四步铁律（必做）

### 第一步：`ffprobe` 核实原片真实帧率与时长
下剪刀前先查全部原片的真实 `r_frame_rate`、宽高与精确秒数（即梦成片常为 `60fps` 或 `24fps`），草稿 `fps` 一律对齐最高源片帧率（如 `fps=60`）：
```powershell
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,duration -of json input.mp4
```

### 第二步：接缝高频抽帧，精准裁掉“段尾凝固 + 段首迟滞”废帧
AI 视频段间“卡一下”的头号元凶，是**前段末尾 `0.15s–0.35s` 动作减速定格**叠加**后段开头 `0.10s–0.25s` 起步静止**。拼接相邻段前，对前段最后 `0.6s` 与后段前 `0.6s` 抽帧用 `read_file` 目检，找到动作仍在运动中的干净切点（Cut on Action），用 `source_timerange` 裁掉两端静止废帧：
```powershell
ffmpeg -sseof -0.6 -i seg1.mp4 -vf "fps=15,scale=640:-1,tile=3x3" -frames:v 1 seam_seg1_tail.jpg -y
ffmpeg -ss 0 -t 0.6 -i seg2.mp4 -vf "fps=15,scale=640:-1,tile=3x3" -frames:v 1 seam_seg2_head.jpg -y
```

### 第三步：按切镜类型选“丝滑过渡”方式（防转场拉扯死帧）
1. **同机位/微跳接缝（如 S1.5 → S02 同景微错位）**：
   - 在**前一个** `VideoSegment` 上加短促柔和转场：`seg1.add_transition(draft.TransitionType.叠化, duration="0.25s")`（或 `闪黑` `"0.2s"`）；
   - **关键前提**：`seg1` 尾部与 `seg2` 头部必须在 `source_timerange` 中多裁掉至少 `0.2s–0.3s` 留作动态余量（Handle），确保叠化区间内两边画面都在动，不能拿边界静止帧硬拉叠化。
2. **正反打 / 大换机位硬切**：
   - 不乱套花哨转场；保持动作发力点硬切，同时给每段原生视频音轨加微淡入淡出 `seg.add_fade("0.12s", "0.12s")` 消除音频切点爆音，并在独立音效轨压一颗跨切点的 `Whoosh` / 环境声桥（J-Cut：后段声音提前 `0.15s–0.25s` 进场）实现听觉无感过渡。

### 第四步：建轨、落版与保存验收
业务构建脚本放在项目目录（如 `./projects/<project>/build_jianying_draft.py`）：
```python
import pyJianYingDraft as draft
from pyJianYingDraft import trange_seconds

draft_folder = draft.DraftFolder(r"<JIANYING_DRAFTS_DIR>")
script = draft_folder.create_draft("项目草稿名", width=1920, height=1080, fps=60, allow_replace=True)

script.append_tracks([
    draft.TrackSpec(draft.TrackType.audio, "bgm"),
    draft.TrackSpec(draft.TrackType.audio, "sfx"),
    draft.TrackSpec(draft.TrackType.video, "main_video"),
    draft.TrackSpec(draft.TrackType.text, "subtitle"),
    draft.TrackSpec(draft.TrackType.text, "title"),
])

cursor = 0.0
# 示例：裁掉开头 0.15s 废帧，取 5.20s 有效运动区间
seg1 = draft.VideoSegment(
    r"./projects/demo/raw/seg1.mp4",
    target_timerange=trange_seconds(cursor, duration=5.20),
    source_timerange=trange_seconds(0.15, duration=5.20),
    volume=0.8,
)
seg1.add_fade("0.1s", "0.12s")
# 如需同景柔和过渡，加在前一段末尾（两段 target_timerange 紧邻）：
seg1.add_transition(draft.TransitionType.叠化, duration="0.25s")
script.add_segment(seg1, "main_video")
cursor += 5.20

# BGM / 字幕 / 标题落版按需挂载（script.import_srt 或 TextSegment）
script.save()
```
保存后核验草稿目录下 `draft_content.json` 与 `draft_meta_info.json` 正常生成、无轨道重叠报错；若需同步给用户直出 60fps 预览 MP4，用 `ffmpeg` `filter_complex`（`trim` + `xfade` + `acrossfade` + `-r 60 -c:v libx264 -crf 18`）输出并亲自用 `read_file` 播放验看接缝流畅度。
