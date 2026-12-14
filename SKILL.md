---
name: zguiyi-ppt-deck
license: Apache-2.0
description: >-
  Conversation-driven slide image workflow for coding agents (Codex, Cursor, Claude
  Code). Classify reference inputs (PPT/PDF/screenshots), plan pages, generate 16:9
  deck images via native tools (e.g. Codex image_gen, Cursor GenerateImage) with
  short prompts, QA in chat, and single-slide retries. No TASK_ROOT by default; see
  references/image-backends.md. Optional batch scripts in references/script-map.md.
description_zh: >-
  对话式 PPT 参考图复刻：判图类型与选页 → 页级计划表 → 用 Codex image_gen / Cursor
  GenerateImage 等逐页 16:9 出图 → QA 与单页重跑。默认不配置 TASK_ROOT；生图后端见
  references/image-backends.md；批处理见 references/script-map.md。
---

# zguiyi PPT Deck（参考图幻灯片套图）

## 默认用法：对话驱动（安装 Skill 即可）

**用户预期**：装好 Skill 后，用自然语言 + 附件就能做一套幻灯片风格图片，**不要**先让用户配置 `TASK_ROOT`、`.env` 或 Python `tools/`。

Agent 在对话中完成全流程：

1. **收素材**：用户上传参考图，或在对话里给出项目内路径；若是 PPTX/PDF，优先请用户导出逐页图或在本机可转换时协助转图，**不要**因缺少批处理脚本而拒绝开始。
2. **判类型**：对照 `examples/source-types/` 与 `examples/index.md`，说明是单页、拼图要拆、整页拼贴保留等；需要时用可用工具裁图/拆图。
3. **定方案**：默认 **10 页**（用户可改页数）；按 `templates/deck-plan.md` 输出 **页级计划表**（`page_role`、参考图、`slide_profile`、`theme_label`、`style_hint`）；**每页一张不同参考图**。
4. **确认**：除非用户说「直接全部生成」，否则 **先展示计划表再出图**；仅 1–2 页试点时先问用户要哪几页。
5. **出图**：按 `references/image-backends.md` 选择后端，用短提示词 **逐页**生成 16:9 位图；有参考图则 **图编/以图生图**；第 1 页通过后可将 `slides/01.png` 作为可选风格锚点。
6. **交付**：对话中展示每页；落盘默认 `output/<deck-slug>/slides/01.png` … 与 `deck-plan.md`（用户指定路径时从其指定）。
7. **QA 与改页**：用户指出页码问题时只重跑该页；报告页海报化时加 `text_heavy` 约束并参考 `examples/d801-bain-report-dense/`。

**禁止的默认行为**：

- 不要一上来列出环境变量、`TASK_ROOT` 或 `tools/*.py` 安装清单。
- 不要假设用户已有本地 `http://127.0.0.1:3014` 服务。
- 不要因没有 manifest 批处理而停止；批处理仅当用户明确要「多 deck、后台跑批」时启用。
- 有位图生图能力时 **禁止** 用 SVG/HTML 代替幻灯片成品。

**生图后端**：必须先读 `references/image-backends.md` 再调用工具。

**对话入口示例（给用户看的）**：

```text
用 zguiyi-ppt-deck：我 uploaded 了参考图，主题是「新能源汽车出海」，做 10 页 16:9 汇报套图，风格学参考但不要抄上面的公司和文案。
```

## 总览

把 PPTX、PDF、模板预览或本地参考图做成 **image-first** 幻灯片套图。默认每源约 10 页；长报告可全页或压缩为 summary-10。质量以 **对话内人工看图** 为准。

## Agent 每轮先做什么

1. 弄清用户本轮目标：新开一套、续做、还是只重跑几页。
2. 查看用户已提供的图/文件/路径，必要时对照 `examples/`。
3. 生图提示词 **简短、中文**；除用户明确要求外 **不写死 `content` 正文**。
4. 生成后在对话中主动做简短 QA 提示（风格是否统一、报告页是否过「海报化」等）。

## 流程分支

| 情况 | Agent 行为 |
| --- | --- |
| **常规（默认）** | 对话收图 → 规划页 → 运行时生图 → 对话 QA / 按页重跑 |
| **用户给了 PPTX/PDF 且无可视图** | 协助导出逐页图或转换；再走路规流程 |
| **用户明确要批处理、manifest、多 deck** | 再引入 `references/workflow.md` 与 `references/script-map.md`，可询问工作区路径 |
| **长报告** | 先确认全页还是 summary-10 |
| **单页质量问题** | 只改该页 prompt 并重生成 |

## 提示词规则

默认短提示词结构：

```text
参考上传图片，借鉴这种设计、配色、字体层级、版式节奏和图文比例，生成一张16:9的“{theme_label}”{page_role}页面。内容改成相似但不同的项目，文案和图片自行生成，不要沿用参考图中的项目名称、人物、地点、标题或图片。{style_hint}同一套内部风格统一，不要水印，不要明显乱码。
```

页级补充（按需）：

- 目录：`这一页按目录或结构页处理，保持参考图的信息层级。`
- 报告/密集页：`保留密集信息、表格或多段说明结构，避免改成单张大图海报。`
- 咨询风跑偏：`不要擅自新增图标、大数字卡片、路线图或数据看板。`

## 参考图选择规则

- 先判原图形态：干净单页、多页预览拼图、混多套风格、单页内部拼贴、长图/contact sheet、竖版页、水印预览、超宽屏、mockup、局部组件等（见 `examples/source-types/`）。
- 拼图 → 拆成单页再一一对应；长图/contact sheet → 只用于挑页，不直接当单页 reference；混风格 → 拆 deck 或只选一种。
- 默认 **一页输出一张参考图**；全页优于乱裁；裁剪保留页边与版式留白。
- 渲染前 agent 自己看一眼参考图是否选对。

细节与页码选择见 `references/agent-decisions.md`。

## 必须由 Agent 判断的部分

- 素材是否真是 PPT/模板参考，是否应过滤。
- 10 页（或用户指定页数）如何覆盖封面、目录、内容、图表、结尾。
- `theme_label`、`page_role`、`style_hint`；输出是风格统一还是内容重复。
- 哪几页要重跑及改什么 prompt。

## 对话交付物（默认）

在对话中至少给出：

- 页级计划表（结构见 `templates/deck-plan.md`）
- 每页生成图（或无后端时的 `references/image-backends.md` 诚实说明）

存档目录建议：

```text
output/<deck-slug>/
  deck-plan.md
  refs/          # 拆页后的参考图（可选）
  slides/01.png …
```

需要与批处理或历史脚本对接时，可额外写 `deck-config.json`（字段借鉴 `examples/d041-clean-pitch-deck/deck-config.json`，`api` 段仅在与自建服务对接时使用，对话模式可省略）。

## 可选：批量工作区与脚本

仅当用户要做 **多批次、后台渲染、与历史 manifest 对接** 时，才使用独立工作区：

```bash
TASK_ROOT=/path/to/your-batch-workspace   # 含 batch-*/、tools/ 等
```

见 `references/workflow.md`、`references/script-map.md`。

## 安全和授权

- 不批量扒付费/登录受限模板，除非用户明确授权。
- 公开可下载材料可用，记录来源；社区站预览仅作视觉参考，勿当可分发素材。