# 样例索引

这些样例来自多批真实 PPT/PDF 参考图复刻任务（节选并脱敏后入库），用来帮助 agent 判断参考图选择、裁剪、提示词和 QA 方式。样例只用于参考流程和质量标准，不要照抄成固定主题、固定文案或固定风格。

优先按“参考原图形态”看 `source-types/`，其次才看下面的行业/风格样例。之前单纯按 pitch deck、年报、地产、图表等风格挑样例是不够的；真正容易出错的是用户给的原图到底是一页 PPT、多页预览拼图、长图汇总、混了多套风格、非 16:9 页面、平台水印预览，还是根本不是 PPT 页面。

每个样例目录通常包含：

- `reference-page-*.png`：可直接作为单页参考图的源页。
- `split-reference-page-*.png`：从拼图或长图中拆出来的逐页参考。
- `source-preview-collage.png`：含多页预览的原始拼图，用于判断是否需要裁剪/拆页。
- `generated-contact-sheet.jpg`：生成后的 10 页 QA 接触表。
- `deck-config.json`：一页一张参考图的配置写法。
- `render-review.md`：有人工/脚本 QA 记录时保留。

## 推荐参考顺序

1. 先看 `source-types/`，判断用户输入图属于哪种原图形态。
2. 再看同类型目录的 `generated-contact-sheet.jpg`，判断这类输出应保留哪些视觉特征。
3. 再看 `reference-page-*.png`、`split-reference-page-*.png` 或 `source-*.png`，确认源参考是一页一图、拼图拆页还是完整页面。
4. 最后看 `deck-config.json`，只借鉴 `refs` 与短提示词结构，不要复制具体主题。

## 原图形态样例

| 目录 | 类型 | 代表文件 | 判断依据 | 正确处理 |
| --- | --- | --- | --- | --- |
| `source-types/00-clean-single-page-reference` | 干净单页参考图 | `source-clean-page.png` | 一张图就是一页完整 PPT，页面边界、标题、主体和页脚都清楚 | 直接作为 `page_01`，一页输出只传这一张参考图 |
| `source-types/01-preview-grid-split` | 一张图里是多页 PPT 缩略图 / 预览拼图 | `source-preview-grid.png`、`01.png` 到 `06.png` | 原图中有多个清晰页面边框，每个缩略图都像独立 PPT 页面 | 要先裁成独立页面参考图，再按 `page_01 -> slide 01` 一一对应；裁剪保留黑边/页边安全余量，不切标题、页码、图表轴、表格线 |
| `source-types/02-mixed-styles-split-decks` | 一张图里混了多套不同风格模板 | `mixed-style-antipattern.png` | 这是用现有 D1000 前样例合成的反例，四块视觉家族明显不同 | 不要合成一套 10 页；要按风格拆成不同 deck，或者只选择其中一种风格作为当前 deck |
| `source-types/03-single-slide-collage-keep-whole` | 一张图本身就是某一页 PPT 的拼贴/栅格版式 | `source-single-slide-grid.png`、`page_01-keep-whole.png` | 虽然页面内部有多块区域，但它们共享同一个页眉、页码、网格和整体版心 | 不要裁成多页；整张作为一个 `page_01` 参考，让模型复刻这一页内部的拼贴结构 |
| `source-types/04-long-contact-overview` | 长图 / contact sheet / 多页汇总预览 | `source-long-contact-overview.png`、`source-pages-contact-sheet.jpg` | 一张长图里包含大量页面缩略图，单页细节已经很小 | 只用于挑选页和判断风格；不要直接传给单页生图。需要从源 PPT/PDF 或对应 page 文件提取清晰单页 |
| `source-types/05-portrait-report-or-poster` | 竖版报告页 / 海报页 / 非 16:9 页面 | `source-portrait-page.png` | 页面是竖版 A4、海报或报告页，不是普通横向 PPT | 先确认目标是继续做 16:9 PPT，还是保留竖版视觉；做 16:9 时只借鉴排版密度、配色和层级，不要机械裁掉上下内容 |
| `source-types/06-watermarked-marketplace-preview` | 带水印、平台印章或商店预览图 | `source-watermarked-preview.jpg` | 图上有明显水印/平台章/下载站预览信息，常见于模板站或小红书预览 | 优先找无水印源或原 PPT；必须用时避开水印区域，不要让模型复刻水印、印章、平台 UI |
| `source-types/07-wide-screen-or-strip` | 超宽屏页面 / 横向条幅 / 发布会大屏 | `source-wide-strip.png` | 宽高比明显大于 16:9，可能是发布会大屏、横幅或多屏拼接 | 不要默认裁成 16:9；先判断目标画幅。若用户要 16:9，只取核心版式节奏和视觉语言，避免把长条硬塞压扁 |
| `source-types/08-mockup-or-non-slide-material` | 不是 PPT 页面，而是 mockup、包装、摄影或素材图 | `source-mockup-material.png` | 图中没有清晰 PPT 页面边界，主体是物料、场景、样机或照片 | 不能直接当 page reference。只可作为配图/质感/品牌氛围参考，或过滤掉 |
| `source-types/09-component-or-detail-reference` | 单个组件、图表、局部模板或低分辨率小图 | `source-component-detail.jpeg` | 图里只有一个表格/图表/组件，或分辨率太低，不足以代表完整页面 | 不要当整套 deck 的完整页面；只能作为某一页的局部结构参考，或用来补少量图表页 |

## 风格和场景辅助样例

| 目录 | 原任务 | 类型 | 为什么选它 | 处理规则 |
| --- | --- | --- | --- | --- |
| `d041-clean-pitch-deck` | `D041_pet-insurance-pitch-deck-presentation-design` | 干净的商业 pitch deck | 封面、概览、内容页层级清楚，适合作为标准 10 页套图正例 | 源图已自然分成页，直接 `page_01 -> slide 01`，每页只传对应一张参考图 |
| `d055-annual-report-dense` | `D055_true-heart-annual-report` | 年报/品牌报告 | 有更密集的文字、图文并列和报告感，能提醒不要生成成海报 | 使用 `text_heavy` 思路，提示词补“保留密集信息结构”，避免单张大图化 |
| `d064-consulting-template` | `D064_consulting-powerpoint-presentation-template-design` | 咨询/公司介绍模板 | 版式偏商务咨询，图标、分栏、图文节奏更规整 | 可借鉴为咨询型 deck；不要额外加夸张图标、路线图或大数字卡片 |
| `d079-preview-collage-split` | `D079_digital-presentation-grid-system-for-indesign` | 单页内部栅格版式 | 原始图不是多页预览拼图，而是一页 PPT 内部的 grid system | 作为整页参考，不要拆成多页；这个目录保留兼容历史命名，准确例子见 `source-types/03-single-slide-collage-keep-whole` |
| `d081-real-estate-image-led` | `D081_echelon-luxury-real-estate-presentation-design` | 地产/图片主导 deck | 大图、留白和高端图文比例明显，适合图像主导类参考 | 保留图片面积、色调和留白节奏，文案和图片主体必须换新 |
| `d637-pricing-table` | `D637_bubble-pricing-tables-for-and` | 复杂表格/价格表 | 有表格、卡片、价格层级，适合测试结构型页面 | 生成时要求保留表格和多列结构，不能改成视觉海报或普通三卡片 |
| `d683-kpi-chart` | `D683_comparative-kpi-bar-diagram-presentationgo` | KPI/图表页 | 图表和数值展示明确，适合金融、经营分析和 dashboard 类页面 | 保持图表骨架、坐标/条形/指标关系，数字内容可由模型自行生成 |
| `d801-bain-report-dense` | `D801_bain-report-b2b-growth-agenda-2026` | 咨询报告密集页 | D1000 前的 Bain 报告型正例，QA profile 为 `report_dense` 且通过记录完整 | 报告页要保留小字号、多段文字、图表和严肃留白；不要自动加大图、插画或宣传海报元素 |

## 不要这样用

- 不要把 D041、D055、D081 这类不同视觉家族混进同一套 deck。
- 不要把 `source-preview-collage.png` 直接作为 10 页共享参考图。
- 不要因为样例里有英文主题，就强制所有新任务用英文；以用户要求为准。
- 不要把 `deck-config.json` 里的具体 `prompt` 原样复制到新任务，只复用短提示词结构。
- 不要用哈希或 OCR 代替人工看图；contact sheet 只是辅助快速浏览。
