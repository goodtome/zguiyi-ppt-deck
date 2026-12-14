# zguiyi-ppt-deck

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**English** | [简体中文](README.md)

Agent Skill for **conversation-driven** slide-style image generation: install in **Codex, Cursor, Claude Code**, or any Skills-capable coding agent, upload reference decks or images, and get a **16:9** image set that matches layout and palette but uses **new copy and visuals**.

**License:** [Apache License 2.0](LICENSE) (SPDX: `Apache-2.0`) — commercial-friendly, explicit patent grant; retain license and copyright notices when you redistribute or modify.

**By default** you do **not** need `TASK_ROOT`, `.env`, or extra Python tools. The agent follows `SKILL.md` to pick references, write short prompts, generate slides one by one in chat, and re-run single pages on request.

**If GitHub is unavailable**, download the package with the Quark app, unzip it, and follow `使用说明.txt`:

- Link: https://pan.quark.cn/s/7afdafa69c5f
- Code: `fENp`

---

## Three steps

### 1. Install the Skill

Copy or symlink this repo into your runtime’s skills directory:

| Runtime | Typical path |
| --- | --- |
| **Codex** | `$CODEX_HOME/skills/zguiyi-ppt-deck` |
| **Cursor** | User skills folder, or `.cursor/skills/zguiyi-ppt-deck` in the project |
| **Claude Code** | Project or user `.claude/skills/` (see your version’s docs) |

```bash
git clone https://github.com/goodtome/zguiyi-ppt-deck.git
# Copy or link into one of the paths above
```

### 2. @ the Skill in chat (or say you want this workflow)

### 3. Attach references + one-line brief

References can be single-slide screenshots, exported PPT images, PDF pages, or template previews (including multi-slide collages—the agent splits them per `examples/source-types/`).

**Example prompts:**

```text
Use zguiyi-ppt-deck: attached is my reference deck. Theme "enterprise digital transformation", 10 slides 16:9. Match layout and colors; replace all company names and copy.
```

```text
I only have one multi-page preview collage—split it and make an 8-slide pitch set.
```

```text
Slide 5 looks too poster-like—re-run as a dense report page; leave the rest unchanged.
```

The agent will: classify inputs → **show a page plan first** → after you confirm, **generate slide by slide** with native image tools → QA in chat → re-run by slide number.

---

## Clients that work well out of the box

| Client | Good for chat + images? | Notes |
| --- | --- | --- |
| **OpenAI Codex** | ✅ Recommended | Built-in `image_gen` / edit; reference image + landscape sizes |
| **Cursor Agent** (2.4+) | ✅ Recommended | `GenerateImage`, `reference_image_paths`, `aspect_ratio: "16:9"` |
| **Claude Code** | ⚠️ Needs MCP | No built-in raster generator; connect an image MCP (e.g. OpenRouter) |
| **Chat-only web UIs** | △ | Can draw images but are not Skill-based coding agents |

The agent picks a backend using [`references/image-backends.md`](references/image-backends.md). You do **not** need to run your own image API gateway for Codex/Cursor (capabilities come from the product subscription).

---

## What you need

| Required | Notes |
| --- | --- |
| Skills-capable agent | Codex, Cursor, Claude Code, etc. |
| Reference material | Chat attachments or paths in the workspace |
| Native image gen/edit in the runtime | Provided by the product; **this repo does not ship API keys** |

| Not required (default) | Notes |
| --- | --- |
| `TASK_ROOT`, manifests | Only for large batch / background jobs |
| `tools/` Python scripts | Advanced; see `references/script-map.md` |
| Self-hosted `127.0.0.1:3014` service | Not used in conversation mode |

If the runtime has **no** image tools, the agent can still produce **page plans and prompts** and explain alternatives (switch client, add MCP, etc.).

---

## Repository layout

```text
zguiyi-ppt-deck/
├── SKILL.md                    # Main agent instructions (conversation-first)
├── agents/openai.yaml
├── templates/deck-plan.md      # Page plan template
├── references/
│   ├── image-backends.md       # Codex / Cursor / MCP routing
│   ├── workflow.md             # Optional batch mode
│   └── …
└── examples/
```

- **`examples/source-types/`** — How to handle collages, long contact sheets, watermarks, etc.
- **`examples/d*/deck-config.json`** — Per-slide refs and short prompts (borrow structure, not themes).

---

## Prompt shape (agent writes this)

```text
Using the uploaded image as reference, match its design, colors, type hierarchy, layout rhythm, and text-to-image ratio. Generate one 16:9 slide for “{theme}” as a {cover/agenda/content…} page. Use a similar but different project; generate new copy and imagery—do not reuse names, people, places, titles, or pictures from the reference. {one style hint} Keep the deck visually consistent; no watermarks or obvious garbled text.
```

(Agents may use the Chinese template in `SKILL.md` when the user prefers Chinese.)

---

## QA

Review images in chat: consistency, no copied brands, report slides not turned into posters, no watermarks or garbled text. Say **slide number + issue**; the agent re-runs only that slide.

---

## Optional: batch automation

For many decks, manifests, and background renders, use a separate `TASK_ROOT` and `tools/` scripts:

- `references/workflow.md`
- `references/script-map.md`

---

## FAQ

**Why a page plan first?**  
Avoid burning quota on ten slides before layout roles are agreed; adjust references or roles before generating.

**Fewer than 10 slides?**  
Say the count in chat, or ask for a pilot (e.g. slides 1–3 only).

**vs. `ppt-master`?**  
This Skill delivers **slide images**; `ppt-master` targets **editable PPTX** workflows.

**Claude Code?**  
Planning and prompts work; raster output needs an image MCP—see `references/image-backends.md`.

---

## License

Released under the **[Apache License, Version 2.0](LICENSE)**.

- Commercial use, modification, distribution, and sublicensing allowed  
- **Patent license** included (often preferred by organizations over MIT alone)  
- When distributing modified versions, document changes and keep license and copyright notices  

Images under `examples/` are for workflow demonstration only. **Third-party deck or brand assets** you reference or generate remain subject to their original licenses.

---

## Reference material and compliance

Public downloadable templates/reports may be used as visual references with attribution in your notes. Do not bulk-scrape paywalled or login-only assets without permission. Behance/Dribbble-style sources are for layout inspiration—do not redistribute their assets as your own.