# AI Video SOP & Skills

一套面向 AI 影视、商业广告与游戏买量的工业化视频制作 **S0–S6 SOP 规范 + 18 套原版单兵 Skill 工具箱**。

## 目录结构

- `AGENTS.md`：总控 SOP 规范（四条死红线、S0–S6 六步流水线、单兵 Skill 路由表）
- `.agents/skills/`：18 套按影视剧组岗位拆分的单兵 Skill（总览见 `.agents/skills/README.md`）
- `docs/SOP_GUIDE.md`：SOP 流程图与日常实操指南
- `docs/TOOLS_REFERENCE.md`：空间防崩三档铁律、提示词防污染四铁律、FFmpeg + OpenFilm 60fps 后期规范
- `docs/AI_REPLICATION_SOP_PLAYBOOK.md`：千川电商与手游买量 AI 复刻方法论

## 快速接入新电脑

1. 克隆本仓库到你的工作目录：
   ```bash
   git clone https://github.com/yaohi682-collab/ai-video-sop-skills.git
   ```
2. 确保本机已配置好生图能力（如 Codex）与即梦画布 CLI（`dreamina-canvas`），以及 `ffmpeg` / `openfilm`（后期直出成片）。
3. 在工作区打开 AI 编程/创作 Agent（支持读取 `AGENTS.md` 与 `.agents/skills/`），直接按自然语言提出视频需求即可自动按 S0–S6 流程推进。
