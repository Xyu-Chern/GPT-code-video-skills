---
name: video-code-studio
description: >-
  全景 AI 编程做视频与纯代码动画导演技能（整合 662 个开源视频 Skill、10 大官方分类手册、16 项端到端实测基准与纯代码成片 SOP）。
  当用户需要以下任一任务时激活本技能：(1) 使用纯代码（HTML5 Canvas / Remotion / HyperFrames / Manim / Three.js / FFmpeg）生成或渲染 2D/3D 动画、宣传片、科普解说、短视频、动效 Logo 或 MV；
  (2) 根据具体视频需求从 662 个开源 AI 视频技能中按分类、星数、技术栈与安全评级精准选型、检索或对比；
  (3) 制作视频分镜脚本、拉片拆解、自动剪辑字幕、B-roll 配对或数字人口播工作流。
---

# Video Code Studio — 个人纯代码视频导演与 662 技能路由库

> **适用平台**：**GPT（Codex / ChatGPT）、Claude（Claude Code）、Gemini（Antigravity / Gemini CLI）均完全适用。**

本技能完整提炼并结构化整合了 [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)（快照日期：`2026-12-11`，共 **662 个**开源视频技能，涵盖 **10 大分类**与 **16 项端到端同题实测**），同时内置「外部 Skill 精准选型」与「零依赖纯代码自主出片」两套可执行工作流。

> **渐进式加载原则**：不要一次性读取所有分类手册。先根据下方「10 大分类路由矩阵」锁定 1–2 个目标分类，或直接运行 [query_skills.py](./scripts/query_skills.py) 精准检索，再按需查阅对应的 `references/*.md` 手册。

---

## 一、10 大分类路由矩阵（全量 662 个技能）

| 分类 ID | 分类名称 | 数量 | 核心适用场景 | 首选 SAFE 标杆（按星数/实测） | 完整分类手册 |
|---|---|---:|---|---|---|
| `general` | 🧱 框架与通用工具包 | 122 | 底层渲染引擎（HyperFrames / Remotion / Manim / Canvas）、通用视频导演框架 | `heygen-com/hyperframes`, `hypit-ai/hypit`, `nexu-io/openmotion`, `remotion-dev/skills` | [01-general-frameworks.md](./references/01-general-frameworks.md) |
| `promo` | 📣 产品宣传与演示 | 123 | SaaS/App 发布片、商业广告、功能演示、Landing Page 动效片 | `feitangyuan/onetake`, `Tejashmakwana/motionmaxxing`, `echris6/motion-video-kit`, `op7418/guizang-product-video-skill` | [02-promo-and-demos.md](./references/02-promo-and-demos.md) |
| `explainer` | 🎓 讲解科普 | 116 | 科普视频、论文/仓库转视频、Vox 风格信息图、教学旁白课程 | `EverMind-AI/Raven/skills/git-story-film`, `Alisa0808/vox-director`, `vincentsch/explainroo`, `HeyChengC/vibe-knowledge-film` | [03-explainers.md](./references/03-explainers.md) |
| `editing` | ✂️ 剪辑与后期 | 76 | 已有素材粗剪、自动字幕、去气口静音、B-roll 插入、剪映/达芬奇联动 | `FireRedTeam/FireRed-OpenStoryline`, `0xsline/OpenChatCut`, `Agentchengfeng/chengfeng-videocut-skills`, `JimLiu/baocut` | [04-editing.md](./references/04-editing.md) |
| `shorts` | 📱 短视频与口播 | 93 | 抖音/小红书/Reels/Shorts 9:16 竖屏爆款、火柴人动画、口播切片 | `kaomei/stickman-video-director`, `artemnovitckii/claude-animation-skills`, `adunext/adu-motion-video`, `lumtekvn/lumreels` | [05-shorts-and-social.md](./references/05-shorts-and-social.md) |
| `avatar` | 🧑‍💼 数字人 | 11 | 虚拟主播、AI 数字人口播、口型同步（Lip-Sync） | `cclank/lanshu-create-ai-presenter-video`, `heygen-com/skills`, `Upload-Post/avatar-mix` | [06-avatars.md](./references/06-avatars.md) |
| `story` | 📖 故事与动画 | 44 | 2D/3D 动画短片、手绘卡通、AI 漫剧、多镜头连贯短剧 | `lemomo-ai/lemo-opuscar`, `alchaincyf/huashu-art-motion`, `JohnHeibel/ClaudeAnimationBase`, `gnipbao/story-to-handdrawn-video` | [07-stories-and-animation.md](./references/07-stories-and-animation.md) |
| `motion` | 🎞 动效与 Logo | 45 | Logo 演绎、动态排版、Lottie/SVG 界面微动效、GIF 工厂 | `diffusionstudio/lottie`, `alexgreensh/anidoodle`, `nolangz/pixel2motion`, `WoYun520/gif-factory` | [08-motion-graphics.md](./references/08-motion-graphics.md) |
| `craft` | 📝 剧本与学习 | 10 | 编剧脚本、爆款拉片拆解、视频逆向复刻分析 | `jtydhr88/screenwriting-skills`, `eternityspring/reelbench-skills`, `gnipbao/minimax-h3-video-reverse-skill` | [09-scripts-and-learning.md](./references/09-scripts-and-learning.md) |
| `music` | 🎵 音乐视频 | 22 | 代码 MV、歌词卡点、节拍同步视觉、手绘/黑胶音乐短片 | `JohnHeibel/PDoomVideo`, `EGSECDA/vocaloid-style-mv-pipeline`, `Joker-chichi/claude-mv-skill`, `10291124jcjc-dotcom/ancient-rap-battle` | [10-music-videos.md](./references/10-music-videos.md) |

- 📊 **16 项端到端同题实测对比与 Opus 5.5 标杆样片**：[00-benchmarks-and-opus-showcase.md](./references/00-benchmarks-and-opus-showcase.md)
- 📦 **全量 662 条双语 JSON 词库**：[skills_catalog.json](./resources/skills_catalog.json)

---

## 二、本地极速检索脚本（零依赖）

当需要跨分类搜索关键词（如「剪映」「Manim」「水墨」「Canvas」「TTS」「Three.js」）或按星数/安全等级过滤时，直接运行内置脚本 [query_skills.py](./scripts/query_skills.py)：

```bash
# 查看全量 10 大分类与语言分布统计
python3 ~/.agents/skills/video-code-studio/scripts/query_skills.py --stats

# 按分类 + 仅安全评级 SAFE 筛选 Top 15
python3 ~/.agents/skills/video-code-studio/scripts/query_skills.py -c story --safe-only -n 15

# 跨全库中英文关键词搜索（支持空格多词 AND 匹配）
python3 ~/.agents/skills/video-code-studio/scripts/query_skills.py -q "remotion 剪映" --safe-only

# 查看 16 个端到端实测通过的技能详情（含耗时、有声/无声、观感结论）
python3 ~/.agents/skills/video-code-studio/scripts/query_skills.py --tested --format detail

# 导出 JSON 供进一步编排处理
python3 ~/.agents/skills/video-code-studio/scripts/query_skills.py -c explainer --min-stars 500 --format json
```

---

## 三、核心选型直觉与安全红线

### 快速决策口诀（源自 16 项端到端实测）
1. **追求最快出一条带声音的非模板成片** → 优先参考 `vincentsch/explainroo`（实测 2.0 分钟有声成片）。
2. **追求贯穿全片的强创意与连贯运镜** → 优先参考 `feitangyuan/onetake`（一镜到底）或 `echris6/motion-video-kit`（高饱满插画风，耗时较长）。
3. **追求可控的 React/TS 工程化自定义设计** → 优先参考 `remotion-dev/skills`（4.5 分钟稳出，但必须由导演明确定义视觉风格，否则易偏默认模板）。
4. **追求 2D 手绘/风格化纯代码动画短片** → 优先参考 `lemomo-ai/lemo-opuscar`（39 种影片风格）、`JohnHeibel/ClaudeAnimationBase`（p5.js 笔触）或直接进入下方**工作流 B（纯代码导演 SOP）**。
5. **已有真人素材需要剪辑、字幕或 B-roll** → 进入 `editing` 类（如 `FireRed-OpenStoryline`、`OpenChatCut`、`baocut`），切勿硬套纯代码生成类技能。

### 安全审查红线（必须严格执行）
- 全量 662 个技能中：`SAFE` 共 640 个，`CAUTION` 共 22 个（如 `OpenMontageInc/OpenMontage` 等）。
- **推荐排序**：默认优先推荐 `SAFE` 评级仓库；若某需求确实高度匹配 `CAUTION` 仓库，必须明确标注其 `CAUTION` 状态与对应审计链接。
- **安装/执行禁令**：未经用户明确确认并人工审阅其脚本内容，**禁止直接执行**任何 `CAUTION` 级仓库的安装脚本或远程拉取命令。

---

## 四、双模式执行工作流

### 模式 A：开源 Skill 选型、拆解与复用
1. **明确目标形态**：确认用户的视频类型（10 大分类之一）、画面比例（16:9 / 9:16）、是否有原始素材、是否需要本地零付费 API。
2. **精准检索**：调用 `query_skills.py` 或查阅对应的 `references/0X-*.md`，筛选出 3–5 个 `SAFE` 候选。
3. **给出结构化对比**：对比候选项目的技术栈（Remotion / HyperFrames / Manim / Canvas / FFmpeg）、星数、是否通过实测、有无声音、预计耗时与适用边界。
4. **按需拉取与吸收**：如用户选定某仓库，可只读拉取该仓库的 `README.md` 与 `SKILL.md`（优先使用浅克隆或原始文件读取），吸收其镜头配方、Prompt 约束或工程脚手架，并在当前项目落地。

### 模式 B：零依赖纯代码自主导演成片 SOP
当用户希望直接「纯代码制作一段动画/宣传片/科普视频」而不安装重型外部框架时，严格遵循以下 6 步闭环：

1. **锁定交付契约**：确认时长（如 15s / 30s）、分辨率（默认 `1920×1080` 或竖屏 `1080×1920`）、帧率（`30fps` 或 `60fps`）、有无配乐/配音/音效、交付路径，并检查本机 `ffmpeg` / `ffprobe` / `node` / `python3` / 浏览器与系统字体。
2. **确定性技术栈选型**：
   - **2D 动画 / 动效 / 电影感特效 / 书法排版** → `HTML5 Canvas 2D`（多图层离屏 Bloom 合成）+ 无头 Chrome 多进程并行逐帧流式写入 `ffmpeg`。
   - **数学/算法/几何原理演示** → `Python Manim`（或 Canvas2D 确定性矢量）。
   - **Web 产品展示 / 组件化模板视频** → `Remotion`（React + TypeScript）。
   - **3D 镜头运镜** → `Three.js / WebGL` + 确定性时间函数 `renderFrame(frame)`（严禁依赖 `Date.now()` 或非确定性随机源）。
3. **编写精确到秒的多幕分镜表**：明确每一幕的起止秒数、景别运镜（推/拉/摇/震动）、核心动作、特效与字幕卡、以及音画同步卡点时间戳（如出招、冲击帧、转场、收尾）。
4. **关键帧视觉自检（强制步骤！）**：
   - 渲染全片前，先导出覆盖全部幕次的 8–12 张代表性关键帧 PNG，并用图像读取工具逐张肉眼审片！
   - 重点排查：前景元素是否遮挡主角面部、字体是否加载正确、角色比例/线条是否穿帮、构图是否出框、特效与动作时机是否对齐。修复后再复检通过。
5. **音频与画面对轨**：
   - 纯代码无外部素材场景：使用 `Python + NumPy` 程序化合成 48kHz 立体声配乐与按分镜时间戳精准对齐的音效（如鼓点、弦乐、风声、水浪、金属碰撞、Hit-stop 重低音），做柔和限幅母带处理（目标 RMS `-14 dBFS` 左右，峰值 `< -0.5 dBFS`）。
   - 旁白解说场景：先生成 TTS 音轨并读取实际时长，再反推每幕镜头时长与字幕时间轴（音频驱动画面，避免声画错位）。
6. **并行渲染与 `ffprobe` 终验交付**：
   - 按帧段多进程并行渲染至高质量 H.264 (`yuv420p`) 片段，无损拼接后与 AAC (`256kbps`, `48kHz` 立体声) 封装为 `+faststart` MP4。
   - **终验红线**：必须运行 `ffprobe` 验证分辨率、帧率、总帧数、精确时长、视频流与音频流全部达标，清理临时构建产物后再向用户交付。
