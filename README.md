# AIGC 创作引擎（v2.0 实战防漂移与爆款节奏版）

面向 **Antigravity** 与 **Codex** 的短剧、漫剧与剧情短片全流程共享主控创作引擎（覆盖 G0 创意立项至 G7 剪辑后期，**以 G3 爆款节奏分镜与 G5 高稳定度 Seedance 2.5 / H3 视频提示词为核心**，支持单段先行试跑或整集批量交付）。阶段路由、公共规则与平台适配入口见 [SKILL.md](SKILL.md)。

## 核心亮点（v2.0）

- **爆款短剧节奏与高密度 2.5 提示词（G3 + G5）**：主力段硬锁 **20–30 秒**（500–850 字高密度），内置首镜前景遮挡平移拉出、说话镜 3–5s 必切、反应镜叠 VO ≤2s、OS 高频切对应画面不发呆、1–2s 动作链、情绪爆点急推大特写及段级统一恒定光线（防多 K 值过曝圣光）。
- **空间零漂移与 GPT 生图经验库内置（G1 + G4）**：内置[服装视觉资产与接戏表](G1-故事与剧本/模板/服装视觉资产与接戏表.md)与[GPT生图与资产拆解经验库模板](G4-角色场景道具与声音资产/模板/GPT生图与资产拆解经验库模板.md)（19/17/16 维拆解、真人 85mm / 3D 国漫四视图、中英双锁脸换装、身材比例补丁、180° 反打）；核心场景默认采用**单一生活化开阔全景主母图（1+N，配齐烟火气陪衬陈设，禁同段双空景打架）**与**多人围桌 U 字形留空近侧站位**。
- **100 项单测护航的程序硬门禁**：`validate_task.py` 自动拦截 `<20s / >30s` 违规时长、冲突正反打双空景、漏挂画内角色（禁“中年男子”泛称）、画外角色标签串入、指南针方位词（东南西北）、面色颜色词、运镜切镜词，以及 SHA256 指纹与 `POST-ID` 前空后贴绑定。

## 公共仓库与双端挂载

本引擎以 `~/.agents/skills/aigc-creation-engine/` 作为唯一源码仓库（本地 Git 管理），两端共用同一套方法论、模板与程序门禁，并通过 `adapters/` 隔离平台工具差异：

| 平台 | 挂载与生效方式 | 平台适配文档 |
|---|---|---|
| **Codex** | 原生自动扫描 `~/.agents/skills/aigc-creation-engine/` | [adapters/codex.md](adapters/codex.md) |
| **Antigravity** | 插件薄壳 `~/.gemini/config/plugins/aigc-creation-engine/` 软链挂载本仓库与 `adapters/antigravity-rules.md` | [adapters/antigravity.md](adapters/antigravity.md) |

## 调用方式

- **在 Codex 中**：输入 `$aigc-creation-engine`，附带当前材料或项目路径、任务范围与交付要求。
- **在 Antigravity 中**：直接说明当前项目目录或材料、任务范围与交付要求即可自动触发。

```text
按当前项目的剧本和分镜，只调整镜头 12 的动作与前后切点。先交文字候选，这轮不出图也不生成视频。
```

项目从 [G0 锁定卡](G0-创意与立项/模板/项目规格与锁定卡.md) 接续。按卡上制作档位执行，作品和阶段记录一律写入当前项目工作区（Antigravity 无活动工作区时落盘在 `~/.gemini/antigravity/scratch/<项目名>`）。

## 内置校验脚本

- G3 分镜初稿结构与台词估时：`G3-分镜设计/scripts/check_storyboard_draft.py`
- G3 制作交接门禁：`G3-分镜设计/scripts/check_handoff.py`
- G4 图片任务校验：`G4-角色场景道具与声音资产/scripts/check_image_task.py`
- G5 视频提示词校验（支持 `--sync-hashes` 与 `--fingerprint`）：`G5-镜头生成/scripts/validate_task.py`

## 共同维护规范

双端协同改动请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)：公共规则改内核、平台工具改 `adapters/`，改动后全量跑通 `G3`/`G4`/`G5` 单测并提交 Git Commit。
