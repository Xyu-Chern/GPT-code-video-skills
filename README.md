# GPT代码生成视频技能包

> **GPT、Claude、Gemini 全平台都适用！**  
> 一站式 **AI 编程做视频与纯代码动画导演 Agent Skill** —— 全量收录并结构化整理 **662 个开源 AI 视频技能与工具包**、**10 大官方分类手册**、**16 项端到端同题实测基准**，以及**零依赖本地检索脚本**与**纯代码自主出片导演 SOP**。  
> 完整兼容 **GPT（Codex / ChatGPT）**、**Claude（Claude Code / Claude Desktop）**、**Gemini（Antigravity / Gemini CLI）** 以及 Cursor / Windsurf 等主流 AI 编程助手。

---

## 核心功能介绍

本技能包（主技能名：`video-code-studio`）采用 **渐进式披露（Progressive Disclosure）** 架构，将 662 个项目的海量信息拆分为轻量主入口、10 份分类手册、结构化 JSON 词库与本地 CLI 工具，避免挤占上下文窗口，核心提供四大能力：

1. **全量 662 技能按类检索与智能路由**
   - 完整覆盖纯代码视频渲染框架、产品宣传片、科普讲解、自动剪辑、竖屏短视频、数字人、动画短片、Logo 动效、剧本拉片与音乐视频 10 大领域。
   - 每条记录均包含中文功能说明、英文原简介、GitHub 直链、实时快照星数、开发语言、开源协议与安全评级。
2. **双模式执行工作流**
   - **模式 A（开源 Skill 精准选型与复用）**：按场景、语言、星数与安全评级秒速筛选候选技能，对比实测耗时与观感，安全吸收目标仓库的 `SKILL.md` 与镜头配方。
   - **模式 B（零依赖纯代码自主导演成片 SOP）**：无需外部付费视频模型，内置 6 步闭环流程——参数契约锁定 → 技术栈选型（Canvas 2D / Remotion / Manim / Three.js）→ 多幕分镜表 → 关键帧视觉自检 → 程序化配乐/音效或 TTS 对轨 → `ffmpeg` 封装与 `ffprobe` 终验。
3. **内置零依赖本地检索 CLI（`scripts/query_skills.py`）**
   - 仅依赖系统 Python 3，无需安装任何第三方库，支持按分类、中英文多关键词、最低 Star、编程语言、实测标签与安全等级毫秒级筛选，支持输出 Markdown 表格、详情或 JSON。
4. **安全评级护栏（`SAFE` vs `CAUTION`）**
   - 全库 662 个技能中：`SAFE` 共 **640** 个，`CAUTION` 共 **22** 个。
   - 主技能指令明确约束 Agent 优先推荐 `SAFE` 仓库，并在遇到 `CAUTION` 级仓库时主动告警、禁止未经人工确认自动执行远程或安装脚本。

---

## 10 大视频技能分类与功能详解

### 分类总览表

| 序号 | 分类 ID | 分类名称 | 数量 | 核心适用场景 | 完整分类手册 |
|---:|---|---|---:|---|---|
| 1 | `general` | 🧱 框架与通用工具包 | 122 | 底层纯代码视频渲染引擎、多管线导演框架与通用视频工具包 | [01-general-frameworks.md](./references/01-general-frameworks.md) |
| 2 | `promo` | 📣 产品宣传与演示 | 123 | SaaS/App 发布片、商业广告、功能演示与 Landing Page 动效片 | [02-promo-and-demos.md](./references/02-promo-and-demos.md) |
| 3 | `explainer` | 🎓 讲解科普 | 116 | 科普解说、论文/代码仓库转视频、Vox 风格信息图与旁白课程 | [03-explainers.md](./references/03-explainers.md) |
| 4 | `editing` | ✂️ 剪辑与后期 | 76 | 已有素材自动粗剪、去静音口癖、字幕特效、B-roll 配对与剪映联动 | [04-editing.md](./references/04-editing.md) |
| 5 | `shorts` | 📱 短视频与口播 | 93 | 抖音/小红书/Reels/Shorts 9:16 竖屏爆款、火柴人动画与口播切片 | [05-shorts-and-social.md](./references/05-shorts-and-social.md) |
| 6 | `avatar` | 🧑‍💼 数字人 | 11 | 虚拟主播、AI 数字人口播、口型同步（Lip-Sync）与虚拟形象驱动 | [06-avatars.md](./references/06-avatars.md) |
| 7 | `story` | 📖 故事与动画 | 44 | 2D/3D 动画短片、手绘卡通、AI 漫剧、多镜头连贯短剧与电影感叙事 | [07-stories-and-animation.md](./references/07-stories-and-animation.md) |
| 8 | `motion` | 🎞 动效与 Logo | 45 | Logo 演绎、片头标题、动态排版、Lottie/SVG 微动效与 GIF 工厂 | [08-motion-graphics.md](./references/08-motion-graphics.md) |
| 9 | `craft` | 📝 剧本与学习 | 10 | 编剧脚本创作、爆款视频逐帧拉片拆解、镜头语言逆向复刻 | [09-scripts-and-learning.md](./references/09-scripts-and-learning.md) |
| 10 | `music` | 🎵 音乐视频 | 22 | 代码驱动 MV、节拍卡点同步、歌词动画、黑胶视觉与手绘音乐短片 | [10-music-videos.md](./references/10-music-videos.md) |

---

### 各分类详细功能说明与标杆代表

- **🧱 1. 框架与通用工具包（`general`，122 个）**  
  面向底层渲染与跨题材视频制作，覆盖 HTML 写视频（`heygen-com/hyperframes`）、React 可编程视频官方技能（`remotion-dev/skills`）、多风格动效技能合集（`iart-ai/motion-skills`）、WebGL/Manim/FFmpeg 编排等基础设施。
- **📣 2. 产品宣传与演示（`promo`，123 个）**  
  专攻软件发布、产品发布会、功能录屏包装与品牌广告。代表项目包括一镜到底创意流（`feitangyuan/onetake`）、电影感宣传动效（`Tejashmakwana/motionmaxxing`）、插画风套件（`echris6/motion-video-kit`）及归藏产品宣传技能（`op7418/guizang-product-video-skill`）。
- **🎓 3. 讲解科普（`explainer`，116 个）**  
  将文章、Git 仓库历史、学术论文或复杂概念自动拆解为带旁白、字幕与进度条的科普片。代表项目包括 Git 历史拍电影（`EverMind-AI/Raven/skills/git-story-film`）、Vox 信息图导演（`Alisa0808/vox-director`）与实测最快有声成片（`vincentsch/explainroo`）。
- **✂️ 4. 剪辑与后期（`editing`，76 个）**  
  聚焦对已有实拍/录屏素材进行智能化后期：对话式剪辑、静音气口剔除、自动加字幕与 B-roll 补帧、导出剪映/达芬奇工程。代表项目有 `FireRedTeam/FireRed-OpenStoryline`、`0xsline/OpenChatCut`、`Agentchengfeng/chengfeng-videocut-skills`、`JimLiu/baocut`。
- **📱 5. 短视频与口播（`shorts`，93 个）**  
  针对抖音、小红书、TikTok、YouTube Shorts 优化的竖屏节奏与强留存视觉，涵盖火柴人叙事（`kaomei/stickman-video-director`）、动态排版口播（`artemnovitckii/claude-animation-skills`）与自动化爆款流水线（`adunext/adu-motion-video`、`lumtekvn/lumreels`）。
- **🧑‍💼 6. 数字人（`avatar`，11 个）**  
  提供数字人主播生成、音频驱动口型同步、虚拟讲解员画中画合成等工作流。代表项目包括 `cclank/lanshu-create-ai-presenter-video`、`heygen-com/skills`、`Upload-Post/avatar-mix`。
- **📖 7. 故事与动画（`story`，44 个）**  
  适合制作完整剧情短片、2D 番剧/手绘卡通与风格化动画。代表项目有 39 种影片风格提示词与样片库（`lemomo-ai/lemo-opuscar`）、35 种艺术画风代码动画（`alchaincyf/huashu-art-motion`）、p5.js 手绘卡通套件（`JohnHeibel/ClaudeAnimationBase`）及日记漫画风动画（`gnipbao/story-to-handdrawn-video`）。
- **🎞 8. 动效与 Logo（`motion`，45 个）**  
  专攻短小精致的高复用视觉组件：Lottie 矢量动效（`diffusionstudio/lottie`）、手绘涂鸦动效（`alexgreensh/anidoodle`）、像素动效（`nolangz/pixel2motion`）、GIF 批量工厂（`WoYun520/gif-factory`）与拼贴 B-roll（`pyang5166/gbro-collage-broll`）。
- **📝 9. 剧本与学习（`craft`，10 个）**  
  覆盖视频前期筹备与复盘：专业编剧分场技巧（`jtydhr88/screenwriting-skills`）、镜头基准评估（`eternityspring/reelbench-skills`）及爆款视频逆向拉片拆解（`gnipbao/minimax-h3-video-reverse-skill`）。
- **🎵 10. 音乐视频（`music`，22 个）**  
  围绕音画强同步与视觉冲击设计：全代码手绘 MV 源码（`JohnHeibel/PDoomVideo`）、术力口风格 MV 管线（`EGSECDA/vocaloid-style-mv-pipeline`）、古风说唱对战（`10291124jcjc-dotcom/ancient-rap-battle`）与纸质黑胶视觉（`Rain-dust/paper-vinyl`）。

---

## 16 项端到端同题实测精选结论

详见 [00-benchmarks-and-opus-showcase.md](./references/00-benchmarks-and-opus-showcase.md)：

- 🥇 **最快出有声非模板成片**：`vincentsch/explainroo`（2.0 分钟，有声，具备独立视觉风格）
- 🥈 **最强一镜到底创意叙事**：`feitangyuan/onetake`（8.5 分钟，有声，连贯不切镜）
- 🥉 **最稳 React/TS 自定义底座**：`remotion-dev/skills`（4.5 分钟，渲染稳定，适合明确给定视觉方向的定制设计）
- 💡 **实用建议**：纯代码定制短片不强制依赖重型框架（如 `hyperframes` 15 秒实测需 23.5 分钟）；简单场景可直接启用本包内置的**纯代码导演 SOP** 高速出片。

---

## 目录结构

```text
.
├── README.md                                   # 项目说明、10大分类与功能总览
├── SKILL.md                                    # Agent Skill 主指令文件（含路由矩阵与双模式 SOP）
├── LICENSE                                     # MIT 开源许可
├── scripts/
│   └── query_skills.py                         # 零依赖 Python 3 本地秒查/筛选工具
├── resources/
│   └── skills_catalog.json                     # 全量 662 条双语结构化技能数据库
└── references/
    ├── 00-benchmarks-and-opus-showcase.md      # 16项端到端实测对比与标杆案例
    ├── 01-general-frameworks.md                # 🧱 框架与通用工具包（122）
    ├── 02-promo-and-demos.md                   # 📣 产品宣传与演示（123）
    ├── 03-explainers.md                        # 🎓 讲解科普（116）
    ├── 04-editing.md                           # ✂️ 剪辑与后期（76）
    ├── 05-shorts-and-social.md                 # 📱 短视频与口播（93）
    ├── 06-avatars.md                           # 🧑‍💼 数字人（11）
    ├── 07-stories-and-animation.md             # 📖 故事与动画（44）
    ├── 08-motion-graphics.md                   # 🎞 动效与 Logo（45）
    ├── 09-scripts-and-learning.md              # 📝 剧本与学习（10）
    └── 10-music-videos.md                      # 🎵 音乐视频（22）
```

---

## 快速安装与使用

### 1. 安装为本地 AI Agent Skill（GPT / Claude / Gemini 通用）

本技能包采用标准 `SKILL.md` 规范，**GPT、Claude、Gemini 都适用**。将本仓库克隆到对应平台的技能目录即可生效：

```bash
# Gemini / Antigravity / 通用 .agents 规范
git clone https://github.com/zhenbai123/GPT-code-video-skills.git ~/.agents/skills/video-code-studio

# Claude（Claude Code / Claude Desktop）
git clone https://github.com/zhenbai123/GPT-code-video-skills.git ~/.claude/skills/video-code-studio

# GPT（Codex CLI）
git clone https://github.com/zhenbai123/GPT-code-video-skills.git ~/.codex/skills/video-code-studio
```

安装后在对话中直接输入例如：
- 「帮我从视频技能库里找几个适合做 2D 动漫短片且安全评级为 SAFE 的开源方案」
- 「使用 `video-code-studio` 纯代码制作一段 30 秒 1080p 60fps 有声科普动画」

### 2. 命令行直接检索全部 662 个技能

```bash
# 查看 10 大分类统计与编程语言分布
python3 scripts/query_skills.py --stats

# 按分类筛选 SAFE 评级 Top 15
python3 scripts/query_skills.py -c story --safe-only -n 15

# 中英文多关键词组合搜索（AND 匹配）
python3 scripts/query_skills.py -q "remotion 剪映" --safe-only

# 查看 16 项端到端实测详情
python3 scripts/query_skills.py --tested --format detail

# 按最低 Star 导出 JSON
python3 scripts/query_skills.py -c explainer --min-stars 500 --format json
```

---

## 数据来源与致谢

- 技能清单、分类体系、实测数据与安全评级整理自开源项目 [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) 及 [Agent Skills Hub (agentskillshub.top)](https://agentskillshub.top/best/claude-video-skills/)（数据快照日期：`2026-12-11`）。
- 本项目在其基础上进行了全量双语结构化重组、渐进式分类手册拆分、零依赖本地检索引擎封装与纯代码导演 SOP 整合，供个人学习与 AI 视频工作流复用。
