# 脚本索引

脚本默认位于工作区的 `tools/` 目录。执行前先 `cd "$TASK_ROOT"`。本 Skill 仓库 **不包含** 这些脚本，需在 `$TASK_ROOT` 自行维护或从配套工具仓库获取。

```bash
TASK_ROOT=/path/to/your-batch-workspace
# 脚本路径示例：$TASK_ROOT/tools/render_deck.py
```

## 准备阶段

`tools/prepare_local_pptx_compact_batch.py`

- 用于本地 PPTX 源文件生成固定 10 页输出 deck。
- 输入：`--manifest`、`--batch-root`。
- 重要参数：`--force`、`--max-workers`、`--convert-timeout`、`--render-timeout`。
- 输出：批次 manifest、deck configs、screenshots、reference pages、classification index、README。

`tools/prepare_local_pptx_full_batch.py`

- 用于一份保留的 PPTX 对应一套重建 deck，并且可能保留全部源页。
- 输入：`--batch-root`、`--batch-id`、`--deck-start`、`--roots`。
- 重要参数：`--only`、`--force`、`--skip-existing`、`--max-workers`。
- 输出完整 deck configs 和来源/参考图元数据。

`tools/prepare_local_pdf_batch.py`

- 用于带 manifest 的本地 PDF 来源。
- 输入：`--manifest`、`--batch-root`。
- 适合类似 batch 10 的流程。

`tools/prepare_behance_deck.py`

- 用于从一个 Behance 项目 URL 或已有本地参考图文件夹准备 10 页 deck。
- 必须二选一传入 `--source-url` 或 `--refs-dir`。
- 输出复制/下载后的参考图、`deck-config.json`、source ledger 和 deck plan。

`tools/frontload_public_assets_full.py`

- 用于公开来源池，尤其是 batch 6-9。
- 参数：`--batches`、`--only`、`--exclude`、`--limit`、`--force`、`--max-workers`。
- 会在需要时自动提取全页和局部裁剪。

## 公开来源抓取

`tools/harvest_public_batch67.py`

- 抓取 batch 6/7 的公开咨询、金融、投资者、学术和模板资源。
- 参数：`--batch`、`--force`、`--limit-overleaf`、`--limit-presentationgo`、`--sleep-ms`。

`tools/harvest_public_batch8.py`、`tools/harvest_public_batch9.py`

- 用于后续咨询/报告来源的公开资源抓取。

`tools/harvest_behance_source_pool.py`

- 抓取 Behance 预览参考池。
- 参数：`--count`、`--limit-per-query`、`--refs-per-source`、`--query-file`、`--pool-dir`、`--json-out`、`--md-out`、`--dry-run`。

`tools/download_source_pool_images.py`

- 从 source-pool metadata JSON 下载图片。
- 参数：metadata 路径、`--pool-dir`、`--workers`、`--retries`。

## 渲染阶段

`tools/run_manifest_render_batch.py`

- 通过本地 OpenAI 兼容图片 API 批量渲染。
- 内部调用 `tools/render_deck.py`。
- 服务基址由环境变量指定，常见默认：`IMAGE_API_BASE_URL=http://127.0.0.1:3014`。
- 参数：`--manifest`、`--batch-root`、`--max-workers`、`--retries`、`--retry-wait`、`--quality-attempts`、`--force-regenerate`、`--only`。

`tools/render_deck.py`

- 通过本地 OpenAI 兼容图片 API 渲染单套 deck config。
- 有 refs 时走 `/v1/images/edits`，无 refs 时走 `/v1/images/generations`。
- 参数：config 路径、`--slides`、`--skip-generate`、`--skip-compose`、`--force-regenerate`、`--retries`、`--qa-profile`、`--quality-attempts`。

`tools/run_manifest_render_batch_tuzi.py`

- 通过 Tuzi 或 Yunwu 等 OpenAI 兼容网关批量渲染。
- 参数：`--provider tuzi|yunwu`，以及同类批量渲染参数。
- API key 从环境变量或 `$TASK_ROOT/.env` 读取（勿把密钥提交到 Git）。

`tools/render_deck_tuzi.py`

- 通过 Tuzi/Yunwu 渲染单套 deck config。
- 页级参数与 `render_deck.py` 基本一致。

## 监控和 QA

`tools/track_render_progress.py`

- 汇总 generated root 下的渲染进度。
- 参数：`--generated-root`、`--log-path`。

`tools/check_reference_quality.py`

- 检查参考图覆盖和明显缺失。

`tools/audit_template_similarity.py`

- 可作为辅助相似度审计，但不能替代人工视觉 QA。

`tools/build_batch11_hybrid_render_plan.py`

- 根据 page profile 和 distinctiveness metrics 构建全页生成 vs summary-10 的渲染计划。
- 参数：`--batch-root`、`--full-threshold`、`--summary-slides`、`--force-full`、`--force-summary`。

## Provider 说明

本地 OpenAI 兼容图片服务：

- 基址：`IMAGE_API_BASE_URL`（常见 `http://127.0.0.1:3014`）
- 渲染接口：`/v1/images/generations` 和 `/v1/images/edits`
- 常见 config：`model: gpt-image-1`、`size: 1792x1024`、`quality: high`

Tuzi/Yunwu 等网关：

- 脚本：`render_deck_tuzi.py`
- provider 值：`tuzi`、`yunwu`
- 常见 config：`aspect_ratio: 16:9`、`image_size: 2K`、`quality: medium`、`output_format: png`
- API key：`TUZI_API_KEY`、`YUNWU_API_KEY` 或 `$TASK_ROOT/.env` 中对应变量

## 常用命令

渲染所有缺失页，不重复已有 raw 图片：

```bash
python3 tools/run_manifest_render_batch_tuzi.py \
  --manifest batch-16/batch-16-manifest.json \
  --provider yunwu \
  --batch-root batch-16 \
  --max-workers 4
```

重跑指定失败页：

```bash
python3 tools/render_deck_tuzi.py \
  batch-16/generated/D1601_song-style-culture-commerce/deck-config.json \
  --provider yunwu \
  --slides 6,7,10 \
  --force-regenerate
```

准备固定 10 页本地 PPTX 批次：

```bash
python3 tools/prepare_local_pptx_compact_batch.py \
  --manifest batch-13/source-selection-manifest.json \
  --batch-root batch-13 \
  --max-workers 4
```
