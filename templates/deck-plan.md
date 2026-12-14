# Deck 计划：{theme_label}

- **页数**：{N}
- **画幅**：16:9
- **源图形态**：{source_type_summary}
- **风格一句话**：{style_hint}

## 页级计划

| 页 | page_role | 参考图 | slide_profile | 备注 |
| --- | --- | --- | --- | --- |
| 1 | 封面 | … | visual | |
| 2 | 目录/议程 | … | mixed | 源有目录则尽量保留位次 |
| … | … | … | visual / mixed / text_heavy | |
| N | 结尾/总结 | … | visual | |

## 每页 prompt（简短中文）

### 01 {page_role}

```text
{slide_prompt}
```

### 02 …

## 生成状态

| 页 | 状态 | 说明 |
| --- | --- | --- |
| 1 | 待生成 / 已通过 / 待重跑 | |

> Agent：默认先填本表给用户确认，再逐页调用生图后端。用户要求存档时写入 `output/{deck-slug}/deck-plan.md`。