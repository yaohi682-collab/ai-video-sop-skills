# AI 影视商业剧组 · 单兵 Skill 工具箱（17 员原版 · 零重叠）

本目录按真实影视剧组岗位配置了 **17 套经过源码核验、互不重叠的原版单兵 Skill**（外加全局即梦 `dreamina-canvas-cli`）。使用时按下方路由表直接点名调用对应岗位，不搞大杂烩融合。

---

## 零、资产美术组（先锁角色 / 场景 / 道具资产）

| 你的需求 | 点名调用 | 来源仓库（原版） | 核心专长 |
| :--- | :--- | :--- | :--- |
| **角色定妆照/三视图、场景多视角宫格、核心道具/产品资产图设计** | `sd-asset-engine` | `lixiaoxiao9888-create/manju-laoli-skill` | 角色/场景/道具三清单提取、人物肖像与一致性锚点、场景宫格与道具锁定模板 |

---

## 一、导演组（按赛道选 1 个主导演）

| 你的创作需求 / 赛道 | 点名调用 | 来源仓库（原版） | 核心专长 |
| :--- | :--- | :--- | :--- |
| **香水 / 眼镜 / 珠宝 / 消费品商业 TVC 广告** | `seedance-tvc-director` | `nutllwhy/seedance-tvc-director` | Seedance 2.5 商业广告导演（15s/30s、五段受力链、九宫格分镜、旁白防泄漏） |
| **汽车 / 摩托 / 载具速度大片** | `seedance-car-vehicle` | `LearnPrompt/awesome-seedance` | 载具专项（部件锁定法、贴地追拍、一秒一机位、汽车防崩清单） |
| **游戏 CG 预告片 / 电影先导 Teaser / 史诗发布预告** | `cinematic-trailer-production` | `calesthio/generative-media-skills` | 三幕预告片结构、Beat Map 节拍表、旁白/Title Card 排版、声画递进、AI 视频转译与预告片 QA |
| **漫剧 2D / 国漫仙侠 / 科幻机甲 / 游戏 3D 打斗** | `seedance-2-5-fight-director` | `liyue-aigc/seedance-2-5-fight-director` | Seedance 2.5 高燃打斗引擎（七拍力学、耗时反推、国漫/科幻双手册、双产线） |
| **电影大师风格 / 剧情短片 / 剧情软广分镜** | `shanyin-director-master` | `Shanyin-ai/shanyin-director-master` | 世界顶级电影大师风格库、跨类型组合、标准九列分镜表 |

---

## 二、技术工种组（按需叠加，精准拉满质感）

| 需要强化的技术维度 | 点名调用 | 来源仓库（原版） | 核心专长 |
| :--- | :--- | :--- | :--- |
| **摄影与运镜** | `seedance-camera` | `Emily2040/seedance-2.0` | 焦段、运动轨迹、希区柯克变焦、遮挡运镜语法 |
| **灯光与材质光影** | `seedance-lighting` | `Emily2040/seedance-2.0` | 物理布光、光比、伦勃朗光、冷暖轮廓光、玻璃/金属质感（香水/眼镜/汽车必配） |
| **视觉特效与蒙版/转场** | `seedance-vfx` | `Emily2040/seedance-2.0` | 遮挡/蒙版擦除转场、粒子、水雾、烟火、能量特效与材质变形 |
| **音效与声场设计** | `seedance-audio` | `Emily2040/seedance-2.0` | 物理 Foley 拟音（喷雾 ASMR、引擎低频、兵器弹反）、环境底噪与配乐节奏 |
| **抽卡翻车急诊** | `seedance-troubleshoot` | `Emily2040/seedance-2.0` | 针对手崩、产品变形、动作漂移、节奏太慢/太快，精准定位单点修改 |

---

## 三、编剧与转化组（剧情带货 / 爆款拆解）

| 你的需求 | 点名调用 | 来源仓库（原版） | 核心专长 |
| :--- | :--- | :--- | :--- |
| **剧情带货台词 / 潜台词 / 金句** | `sw-dialogue` | `jtydhr88/screenwriting-skills` | 麦基《对白》大师体系、三边对话无痕植入、彻底去掉硬广说明书味 |
| **参考视频逐镜逆向拉片与复刻方案（输出 VIDEO.md + HTML 报告）** | `rea-video` | `JuneYaooo/rea-video` | 逐镜识别实拍/AI/3D/2D/代码动效，拆切点、运镜、布光、字幕包装、人声/BGM/音效卡点与复刻素材清单 |
| **爆款短视频钩子拆解与改写** | `hook-lab` | `hongfamonvAI/hook-lab` | 拆解抖音/TikTok/小红书前 3 秒 Hook 与高转化脚本结构 |

---

## 四、视频出片引擎、跨模型兜底与后期剪辑

| 你的需求 | 点名调用 | 来源仓库（原版） | 核心专长 |
| :--- | :--- | :--- | :--- |
| **即梦画布视频/音频生成（默认主力出片，Seedance 2.5 等）** | `dreamina-canvas-cli` | `即梦官方 CLI`（本机独立安装） | 即梦画布管理、Seedance 2.5 等视频/音频/图片生成、主体复用、询价与产物下载 |
| **切去用 MiniMax H3 出片** | `minimax-h3-prompt-writing` | `MiniMax-AI/MiniMax-H3`（官方） | MiniMax H3 全模态视频与原生双声道音频官方提示词规范 |
| **透明通道电影字幕、金句与品牌落版层（配 FFmpeg 原生 60fps 底片直出成片主力）** | `openfilm` | `openfilm`（官方） | `openfilm render --alpha` 导出透明包装层再用 FFmpeg `overlay` 叠到原生 60fps 原片上（严禁放 `<video>` 重录原片） |
| **进剪映客户端手动精修 / 开会员 AI 超清（60fps 原生草稿）** | `pyjianyingdraft` | `GuanYixuan/pyJianYingDraft` | 自动生成 60fps 剪映专业版工程，支持精准裁死帧、叠化转场、多轨混音与字幕导入 |

---

## 快速召唤示例
- **拍香水/眼镜广告**：`用 seedance-tvc-director + seedance-lighting，帮我做一条 15 秒高端木质调香水 16:9 商业广告`
- **拍漫剧/游戏高燃打斗**：`用 seedance-2-5-fight-director + seedance-vfx，写一段 15 秒国漫 2D 剑客夜战`
- **拍剧情带货**：`先用 sw-dialogue 写一段 15 秒眼镜剧情带货的反差对白，再用 seedance-tvc-director 转成 Seedance 2.5 提示词`
- **复刻参考视频**：`用 rea-video 把这条参考视频拆成 VIDEO.md，换上我们的产品按 Seedance 2.5 复刻`
- **抽卡翻车救急**：`用 seedance-troubleshoot 诊断一下这段提示词为什么戒指旋转时变形了`
