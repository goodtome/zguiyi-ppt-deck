# zguiyi-ppt-deck

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**简体中文** | [English](README.en.md)

在 **Codex、Cursor、Claude Code** 等支持 Agent Skills 的环境里，**安装后通过对话**就能把参考 PPT/图片做成一套 **16:9 幻灯片风格生图**（风格相近、文案与配图换新）。

**License:** [Apache License 2.0](LICENSE) — 商业友好，含明确专利授权；二次开发需保留版权与许可证声明。

**默认不需要**配置 `TASK_ROOT`、`.env` 或额外 Python 工具；Agent 按 `SKILL.md` 在对话里完成选图、写提示词、逐页出图和改页。

**不能使用 GitHub 时**，用夸克 APP 下载安装包（解压后看 `使用说明.txt`）：

- 链接：https://pan.quark.cn/s/7afdafa69c5f
- 提取码：`fENp`

---

## 三步使用

### 1. 安装 Skill

把本仓库放进运行时能发现的 skills 目录，例如：

| 环境 | 典型路径 |
| --- | --- |
| **Codex** | `$CODEX_HOME/skills/zguiyi-ppt-deck` |
| **Cursor** | 用户 skills 目录，或项目 `.cursor/skills/zguiyi-ppt-deck` |
| **Claude Code** | 项目或用户 `.claude/skills/`（以你当前版本文档为准） |

```bash
git clone https://github.com/goodtome/zguiyi-ppt-deck.git
# 再复制或链接到上述 skills 目录
```

### 2. 在对话里 @ Skill 或说明要用本流程

### 3. 上传参考素材 + 一句话需求

参考图可以是：单页截图、PPT 导出的图片、PDF 页图、模板预览（拼图也可，Agent 会按规范拆分）。

**示例提示：**

```text
用 zguiyi-ppt-deck：附件是参考 deck，主题是「企业数字化转型」，做 10 页 16:9，
学参考的版式和配色，公司和文案全部换成新的。
```

```text
只有这一张多页预览拼图，请拆页后做 8 页路演套图。
```

```text
第 5 页太像海报了，按报告密集页重跑；其它页别动。
```

Agent 会：判断图类型 → **先给页级计划表** → 你确认后用环境自带生图 **逐页出图** → 对话里 QA → 按页码重跑。

---

## 哪些客户端适合「装 Skill + 对话出图」

| 客户端 | 是否适合开箱出图 | 说明 |
| --- | --- | --- |
| **OpenAI Codex** | ✅ 推荐 | 内置 `image_gen` / 图编，参考图 + 横向尺寸 |
| **Cursor Agent**（2.4+） | ✅ 推荐 | `GenerateImage` + `reference_image_paths` + `16:9` |
| **Claude Code** | ⚠️ 需接 MCP | 无内置位图生成，需 OpenRouter 等图像 MCP |
| **纯聊天网页** | △ | 能画图但不是装 Skill 的 coding agent |

Agent 按 [`references/image-backends.md`](references/image-backends.md) 自动选后端，**不要求**你配置 API 网关（Codex/Cursor 订阅内能力由产品提供）。

---

## 你需要准备什么

| 必需 | 说明 |
| --- | --- |
| 支持 Skills 的 Agent | Codex / Cursor / Claude Code 等 |
| 参考素材 | 对话附件或告诉 Agent 项目里的文件路径 |
| 运行时自带的生图能力 | 由产品订阅或模型能力提供；**本仓库不配 API Key** |

| 不必（默认） | 说明 |
| --- | --- |
| `TASK_ROOT`、manifest | 只有要做大批量后台任务时才需要 |
| `tools/` Python 脚本 | 见 `references/script-map.md`，高级可选 |
| 自建 `127.0.0.1:3014` 图服务 | 对话模式不依赖 |

若对话环境 **没有** 图生/图编能力，Agent 仍可按本规范完成 **分镜、提示词和页级计划**，并说明当前环境无法出图时的替代方式（例如换到带生图的模型或客户端）。

---

## 本仓库里有什么

```text
zguiyi-ppt-deck/
├── SKILL.md                    # Agent 主流程（对话驱动为默认）
├── agents/openai.yaml
├── templates/deck-plan.md      # 页级计划表模板
├── references/
│   ├── image-backends.md       # Codex / Cursor / MCP 怎么出图
│   ├── workflow.md             # 可选批处理
│   └── …
└── examples/
```

- **`examples/source-types/`**：拼图、长图、水印预览等怎么处理的图例。
- **`examples/d*/deck-config.json`**：页级参考与短 prompt 写法（Agent 借鉴结构，不抄主题）。

---

## 提示词长什么样（Agent 会自动写）

```text
参考上传图片，借鉴这种设计、配色、字体层级、版式节奏和图文比例，生成一张16:9的“{主题}”{封面/目录/内容页…}页面。内容改成相似但不同的项目，文案和图片自行生成，不要沿用参考图中的项目名称、人物、地点、标题或图片。{一句风格提示}同一套内部风格统一，不要水印，不要明显乱码。
```

---

## QA 怎么做的

在对话里看图即可：风格是否统一、是否抄了参考里的品牌、报告页有没有被做成「大海报」、有没有水印或乱码。不满意就说 **页码 + 问题**，Agent 只重跑那一页。

---

## 可选：批量自动化（高级）

多 deck、manifest、后台并行渲染时，才需要独立工作区 `TASK_ROOT` 和 `tools/` 脚本。流程见：

- `references/workflow.md`
- `references/script-map.md`

---

## 常见问题

**为什么要先出计划表？**  
避免 10 页一次性生图浪费额度；你可先改页码分工或参考图再生成。

**可以少于一键 10 页吗？**  
可以，对话里说明页数；或「先只做第 1–3 页试点」。

**和 `ppt-master` 区别？**  
本 Skill 交付 **幻灯片图片**；`ppt-master` 偏向 **可编辑 PPTX** 工作流。

**Claude Code 能用吗？**  
能用来规划与写 prompt；出图需接图像 MCP，见 `references/image-backends.md`。

---

## 开源协议

本项目以 **[Apache License 2.0](LICENSE)** 发布（SPDX: `Apache-2.0`）。

- 允许商业使用、修改、分发与子许可  
- 附带**专利授权**（相对 MIT 更利于企业采纳）  
- 分发修改版时需注明变更、保留原许可证与版权声明  

示例图与 `examples/` 内素材仅作流程演示；用本 Skill 生成或引用的**第三方 PPT/品牌素材**之版权仍归原作者，请自行遵守授权。

## 参考素材的使用边界（内容合规）

公开可下载的模板/报告可作视觉参考并记录来源；付费站、登录墙资源勿未授权批量抓取；Behance/Dribbble 等仅学版式，勿分发原图资产。