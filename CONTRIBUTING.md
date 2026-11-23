# 共同维护与贡献规范

本仓库（`~/.agents/skills/aigc-creation-engine/`）由 **Antigravity** 与 **Codex** 共同维护、共用同一套源码。任何一端优化工作流或修脚本时，必须遵守以下分层规范，避免互相覆盖或把单一平台工具名污染回公共内核：

## 1. 分层修改原则

| 改动性质 | 修改目录 / 文件 | 规范要求 |
|---|---|---|
| 创作方法论、模板字段、质控标准、模型提示词规范 | `SKILL.md`（公共部分）、根指南、`G0`–`G7` 阶段说明与模板 | 保持平台中立，**严禁**写入单一平台专有工具名（如 `invoke_subagent`、`read_file`、`ask_question`、`swarm`、`collaboration.spawn_agent`、`view_image`、`image_gen.imagegen`、`qwen25-audio-understanding`） |
| 校验脚本与单元测试 | `G3`/`G4`/`G5` 下的 `scripts/*.py` | 纯 Python 3 标准库为主；修改后必须兼容两端已有模板和测试用例 |
| 某端特有的工具调用、看听审方式、交互确认或自动规则 | `adapters/antigravity.md`、`adapters/antigravity-rules.md`、`adapters/codex.md` | 仅修改对应平台文件；Antigravity 红线同步通过软链接生效于 `~/.gemini/config/plugins/aigc-creation-engine/rules/AGENTS.md` |

## 2. 改前看记录，改后必测必提交

1. **改前查看近期改动**：了解另一端是否刚调整过相关文件：
   ```sh
   git -C ~/.agents/skills/aigc-creation-engine log -5 --oneline
   ```
2. **改后全量跑通 3 组单元测试**（任何改动都不得破坏现有门禁）：
   ```sh
   python3 -m unittest discover -s ~/.agents/skills/aigc-creation-engine/G3-分镜设计/scripts -p "test_*.py"
   python3 -m unittest discover -s ~/.agents/skills/aigc-creation-engine/G4-角色场景道具与声音资产/scripts -p "test_*.py"
   python3 -m unittest discover -s ~/.agents/skills/aigc-creation-engine/G5-镜头生成/scripts -p "test_*.py"
   ```
3. **更新模型模板后同步摘要**：若修改 `G5-镜头生成/模型模板/*.md`，同步更新 `G5-镜头生成/模型模板/分支配置.json` 中的对应 `template_sha256`。
4. **提交清晰的 Git Commit**：使用语义前缀 `[core]`、`[scripts]`、`[adapter:antigravity]` 或 `[adapter:codex]` 提交改动，方便另一端下次接力与必要时快速回滚。
