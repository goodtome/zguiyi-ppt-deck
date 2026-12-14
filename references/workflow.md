# 工作流程

> **默认请走 `SKILL.md` 里的「对话驱动」**：用户安装 Skill 后通过附件与对话逐页出图，不依赖本文中的 `TASK_ROOT` / `tools/`。  
> 本文适用于用户 **明确要求** 多批次、manifest、后台批渲染或与历史任务目录对接时。

## 1. 建立上下文

先定位这些内容：

- 用户指定的源文件夹或 source roots
- 已有 `batch-*/README.md`
- 已有 `batch-*-manifest.json`
- 已生成 deck 文件夹和 `deck-config.json`
- 日志和 `render-status.md`
- QA 图、contact sheet、参考图接触表

用 `find`、`rg` 和直接看图建立真实进度。不要只看文件夹名称就判断批次是否完成。

## 2. 准备本地 PPTX/PDF 来源

如果本地 PPTX 要生成固定 10 页图片 deck，先创建类似这样的 manifest：

```json
{
  "batch_id": "13",
  "source": "local PPTX shortlist",
  "decks": [
    {
      "deck_id": "D1301",
      "folder": "D1301_example-topic",
      "title": "Example Topic",
      "brand": "Example Topic",
      "theme_label": "Example Topic",
      "source_name": "source file stem",
      "source_pptx": "/abs/path/source.pptx",
      "scene_family": "academic_teaching_template",
      "visual_family": "blue_editorial"
    }
  ]
}
```

然后执行：

```bash
cd "$TASK_ROOT"
python3 tools/prepare_local_pptx_compact_batch.py \
  --manifest batch-XX/source-selection-manifest.json \
  --batch-root batch-XX \
  --max-workers 4
```

只有在明确要重建截图、配置并清空该批次已生成图片时，才加 `--force`。

如果本地 PPTX 要一份源文件对应一整套长 deck，使用：

```bash
python3 tools/prepare_local_pptx_full_batch.py \
  --batch-root batch-XX \
  --batch-id XX \
  --deck-start 1101 \
  --roots "/abs/source/root/a::/abs/source/root/b" \
  --max-workers 4 \
  --skip-existing
```

如果是本地 PDF manifest，使用：

```bash
python3 tools/prepare_local_pdf_batch.py \
  --manifest batch-XX/batch-XX-manifest.json \
  --batch-root batch-XX \
  --max-workers 4
```

## 3. 选择或修正参考页

准备完成后检查：

- 有的话看 `screenshots/<deck>/<source>/contact-sheet.jpg`
- 看 `generated/<deck>/reference-pages.json`
- 看 `generated/<deck>/deck-config.json`
- 确认每个 slide 都指向自己的 reference key

如果脚本选出的参考页较弱，手动修 manifest/config，再按需局部重建。好的 10 页 deck 通常包含封面、目录、1-2 页策略/内容页、视觉拼图页、源文件有的话加入密集报告/表格页，以及结尾或转场页。

## 4. 渲染

走本地 OpenAI 兼容图片服务（`run_manifest_render_batch.py` / `render_deck.py`）：

```bash
python3 tools/run_manifest_render_batch.py \
  --manifest batch-XX/batch-XX-manifest.json \
  --batch-root batch-XX \
  --max-workers 4 \
  --retries 2
```

走 Tuzi/Yunwu 等第三方 OpenAI 兼容图片网关：

```bash
python3 tools/run_manifest_render_batch_tuzi.py \
  --manifest batch-XX/batch-XX-manifest.json \
  --provider yunwu \
  --batch-root batch-XX \
  --max-workers 4 \
  --retries 1
```

用 `--only D1601,D1602` 限定 deck 范围。只有要替换已有 raw 图时才用 `--force-regenerate`。不加 force 时，重启会复用已有 raw 图，不会重复生成已完成页。

渲染单个 deck 的指定页：

```bash
python3 tools/render_deck_tuzi.py \
  batch-XX/generated/DXXXX_folder/deck-config.json \
  --provider yunwu \
  --slides 3,7 \
  --force-regenerate
```

报告密集型 deck 保留 `qa_profile: report_dense`，或命令里加 `--qa-profile report_dense`。

## 5. 监控

使用：

```bash
python3 tools/track_render_progress.py --generated-root batch-XX/generated
```

同时检查：

- `batch-XX/logs/*.log`
- `batch-XX/render-status.md`
- 每套的 `qa/render-review.md`
- 每套的 `qa/contact-sheet.jpg`

不要只因为进程退出就说完成。必须确认每个预期页面都有 `slides/*.png`，并且人工 QA 通过。

## 6. QA 和重跑

人工 QA 检查：

- 参考相似度：设计、配色、层级、版式节奏是否保留下来。
- 生成内容：同一个 deck 主题内，文案和图片是否与源图相似但不同。
- 页面职责是否重复，除非是刻意的章节系列。
- 图片主体是否在太多页面里重复。
- 是否有坏裁剪、切边、低对比、水印、明显乱码、畸形图表/设备/人物。
- 报告页是否仍像报告页，不应变成普通大图海报。

如果只有少数页面失败，只重跑这些页。先改 `deck-config.json` 中对应 slide 的 prompt，再运行 `render_deck*.py --slides N --force-regenerate`。

## 7. 后台运行

长批次可后台启动，并输出日志：

```bash
nohup python3 tools/run_manifest_render_batch_tuzi.py \
  --manifest batch-XX/batch-XX-manifest.json \
  --provider yunwu \
  --batch-root batch-XX \
  --max-workers 8 \
  > batch-XX/logs/render-$(date +%Y%m%d-%H%M%S).log 2>&1 &
```

记录 PID，定期检查日志和输出数量。如果额度耗尽，后续不加 `--force-regenerate` 重启，正常不会重复已经生成的 raw 图片。
