# Antigravity 平台执行与工具映射

本文件仅记录在 **Antigravity** 环境中运行 `aigc-creation-engine` 时的工具绑定与平台差异；创作方法论与门禁要求均在公共内核（[SKILL.md](../SKILL.md) 及 `G0`–`G7`）定义。

## 1. 路径与落盘隔离

- 本技能内所有模板、参考与脚本均相对 `SKILL.md` 所在目录定位。
- 作品、素材和项目记录写入用户指定的项目目录或当前活动工作区；若当前无活动工作区，默认在 `~/.gemini/antigravity/scratch/<项目名>` 下建立项目目录，并遵循单向隔离原则，**绝不向插件或技能目录写入作品文件**。

## 2. 独立子代理盲审

严格按[独立子代理复检](../独立子代理复检.md)执行盲审，调用方式如下：

1. **首选只读子代理 `research`**：调用 `invoke_subagent(TypeName="research", Role="<阶段>独立复检", Prompt=...)`。`research` 在独立全新上下文中启动、不继承主代理聊天历史，且不配备文件写入工具并按只读身份约束运行（Prompt 中须同步重申严禁通过任何命令修改文件），同时可通过 `read_file` 直接读取文本、图片、视频和音频文件。
2. **需要额外只读工具时**：使用 `define_subagent(EnableWriteTools=False, ...)` 创建由工具配置强制禁用写入权的独立只读审稿代理。
3. **严禁破坏独立性的调用方式**：禁止使用继承主代理写权限的 `self`（仅靠提示词假定只读）或继承上下文的 `swarm` `fork` 替代独立复检。无法启动干净只读上下文时，如实记录未完成独立复检并保持草稿/未盲审状态。
4. **并行与留痕**：多个互不依赖的场次或生成段可同轮并发多次 `invoke_subagent`。将返回的原始 `conversationId`（附带可点击链接 `[标签](conversation://<conversationId>)`）、所审版本及覆盖数/总数写入复核交接记录及 G5 `draft_review.review_evidence`。

## 3. 结构化确认节点

- G0 立项规格、G2 视听风格候选、关键创作取舍等集中确认节点，优先使用 `ask_question` 给出带推荐项的结构化选项，不把互相牵连的字段拆成零碎追问。

## 4. 原生多模态验收与媒体核查边界

- G4 看图、G5 看生成视频、G6 听音频、G7 回看粗剪与成片，优先用 `read_file` 原生读取实际图片、视频或音频文件进行视听验收，同时结合本地 `ffprobe` / 帧数 / 响度（LUFS / LRA / True Peak）技术测量记录实际覆盖的媒体、时间范围与音轨。
- 不依赖本地音频分析模型（如 `qwen25-audio-understanding`），也不以自动转写或单帧抽帧冒充完整动态观看与听审。
- 若当前环境对长视频完整连续播放或细微口型、空间听感覆盖有限，须将该部分显式保留为「待人眼／人耳复核」，严禁未实看实听宣称已验收。

## 5. 生图、外部生视频与配套技能

- **生图（G3 / G4 / 首尾帧）**：
  - 使用 Antigravity 内置生图时调用 `invoke_subagent(TypeName="image-generator", ...)`，直接绑定预置接口声明 [antigravity_image_generator.schema.json](../G4-角色场景道具与声音资产/模板/antigravity_image_generator.schema.json)（`tool_name: "antigravity.image-generator"`、`entry: "invoke_subagent:image-generator"`、`version_status: "not_exposed"`；跨目录在项目 `图片任务.json` 登记时，填该文件的绝对路径或复制到项目检查目录并计算真实 SHA256）。
  - 角色四视图、场景多角度、首尾帧成组及多参考批量出图也可按实际可用入口使用 `infinite-canvas-operations` 或其他外部生图入口（按实际入口登记官方文档或接口声明）。
- **生视频（G5）**：**不由 Antigravity 生成视频**，视频生成固定走外部模型（即梦 Seedance 2.0 / 2.5、MiniMax H3 等）；代理负责提示词撰写、门禁校验、提交前核对与回传成片入库验收。
- **本机配套技能**：按任务授权调用 `ffmpeg-skill`、`jianying-editor`、`qwen3-tts`、`voxcpm`、`infinite-canvas-operations`。
