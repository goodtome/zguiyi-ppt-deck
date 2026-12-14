# 对话模式：生图后端怎么选

本 Skill 的默认交付物是 **16:9 位图幻灯片**（PNG 等）。Agent 必须优先走 **运行时自带的位图生图/图编**，不要用 SVG、HTML 海报或纯文字描述冒充成图。

## 选择顺序

1. **用户本轮点名** 某后端（例如「用 OpenRouter MCP」）→ 按用户要求。
2. **探测运行时原生工具**（下表）→ 有则用，且优先于自建脚本。
3. **用户已配置的 MCP / Skill**（如 `imagegen`、第三方图 API Skill）→ 说明用途后使用。
4. **都没有** → 先完成页级计划与每页 prompt；明确告知当前环境无法出图，给出换客户端或接 MCP 的建议。**不要**默认抛出 `TASK_ROOT` / `tools/` 清单。

## 各客户端对照

| 运行时 | 原生工具 | 参考图 + 16:9 | Agent 要点 |
| --- | --- | --- | --- |
| **OpenAI Codex** | `image_gen`（内置）；可配合系统 Skill `imagegen` | 用 **edit / 图编** 传入参考图；尺寸选横向（如 `1536x1024`、`2048x1152`、`3840x2160`） | 默认内置 `image_gen`；用户未要求 API 时不要强推 `OPENAI_API_KEY` CLI |
| **Cursor Agent** | `GenerateImage` | `reference_image_paths` + `aspect_ratio: "16:9"` | 无目录参数时生成后 **复制** 到用户要的 `slides/NN.png`；`description` 里写清版式与禁止抄品牌 |
| **Claude Code** | 无通用内置位图工具 | 需 **MCP**（如 OpenRouter `generate-image`）或用户脚本 | Skill 仍负责拆页与 prompt；出图前确认 MCP 已连 |
| **其他 Agent** | 视运行时（如 Hermes `image_generate`） | 查工具 schema | 有 `reference` + 横向比例则对齐本 Skill 的「一页一参考图」 |

## 逐页出图约定（所有后端通用）

- **一页一调**：每页单独调用，对应 **一张** 参考图（`reference_image_paths` 仅含该页 ref，或 Codex edit 单图输入）。
- **先计划后生图**：默认先贴 **页级计划表**（见 `SKILL.md`），用户确认或无疑义后再从第 1 页开始生成。
- **风格锚点**：第 1 页通过后，后续页除页级参考外，可把 **已生成的 `slides/01.png`** 加入 reference（在工具允许时）以统一版式；仍以该页专属参考图为主。
- **报告密集页**：在 `description` / prompt 末尾加强「小字号、多段、表格/图表结构、禁止单张大图海报」；可参考 `examples/d801-bain-report-dense/`。
- **重跑**：只重跑指定页码，沿用同一后端，只改该页 prompt。

## Cursor `GenerateImage` 字段提示

| 字段 | 本 Skill 用法 |
| --- | --- |
| `description` | 本 Skill 短提示词全文 + 16:9 幻灯片、禁止水印与抄参考品牌 |
| `reference_image_paths` | 当前页唯一参考图；可选加 `slides/01.png` 作风格锚点 |
| `aspect_ratio` | `"16:9"` |
| `filename` | 建议 `slide-01.png` … `slide-10.png`，再复制到 `output/.../slides/` |

## Codex `image_gen` / `imagegen` 提示

- 有参考图时走 **编辑/以图生图**，prompt 用本 Skill 中文短句。
- 需要与整套上一页一致时，可在对话中说明「参考上一张生成结果」若工具支持多图输入。
- 用户明确要求 CLI/API 时再使用 `imagegen` 自带 `scripts/image_gen.py` 与 `OPENAI_API_KEY`。

## 无后端时的诚实回复模板

```text
当前环境没有可用的位图生图/图编工具。我已完成 10 页计划与每页 prompt。
你可以选择：1) 在 Cursor / Codex 中重试本 Skill；2) 为 Claude Code 连接图像 MCP；3) 指定自有 OpenAI 兼容 /v1/images/edits 端点让我写最小调用说明。
```