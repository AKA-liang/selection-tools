# 蝉妈妈 — 选品库页面 DOM 结构

**URL**: `https://www.chanmama.com/promotionRank/`

## 搜索框（已有关键词时）

| 元素 | ref | 操作 |
|------|-----|------|
| 搜索输入框 | e37 | textbox `请输入商品链接、标题或者关键词` |
| 搜索按钮 | e38 | button 搜索图标（） |

**操作方式**：type 到 e37 → click e38

## 过滤器

| 元素 | ref | 说明 |
|------|-----|------|
| checkbox 有佣金 | e39 | 过滤有佣金商品（本次工作流默认不过滤）|
| checkbox 40元以上 | e40 | |
| checkbox 新上架 | e41 | |
| checkbox 蝉选高佣 | e42 | |
| radio 昨天/7天/30天 | e46/e48/e50 | 时间维度，默认"昨天" |

## 商品表格（table ref=e444）

### 表头行（ref=e446）
- columnheader 商品（ref=e447）
- columnheader 上架时间（ref=e449）
- columnheader 佣金比例（ref=e453）
- columnheader 昨日销量（ref=e459）
- columnheader 关联达人（ref=e465）
- columnheader 关联直播（ref=e471）
- columnheader 关联视频（ref=e477）
- columnheader 30天销量趋势（ref=e483）

### 商品数据行（rowgroup ref=e485）

每行格式：`cell[商品图+商品名] + cell[上架时间] + cell[佣金比例] + cell[昨日销量] + cell[关联达人] + cell[关联直播] + cell[关联视频]`

**佣金比例格式**：
- `"0.00%"` = 无佣金
- `"蝉选 14% 公开5.00%"` = 蝉选佣金14%，公开5%
- `"28.00%"` = 只有公开佣金28%

**昨日销量格式**：
- 范围值：如 `"2500~5000"`（区间）
- 具体值：如 `"1,106"`（紧随其后的具体数字）
- 优先使用括号内的具体数字作为排序依据

## 热门推荐区（搜索前显示）

搜索后页面顶部有 3 个热门商品推荐卡（generic ref=e374 等），不影响表格数据。

## 操作稳定性说明

- 蝉妈妈是 React SPA，页面渲染依赖 JS，snapshot 后数据在 accessibility tree 中完整
- 每次操作前建议 snapshot 一次确认 ref 未变
- 如果 type 操作超时（30s），改用 navigate URL 方式：`https://www.chanmama.com/promotionRank/?keyword=<关键词>`
