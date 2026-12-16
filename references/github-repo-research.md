# GitHub 开源项目调研（REST API 采集）

适用：用户要求「看下 GitHub 上关于 X 的项目」「出个开源方案对比」，需要一批可信的仓库清单 + 元数据。

## 一、检索式怎么写

```bash
curl -s -H "Authorization: token $(cat ~/ghtoken.txt)" \
  "https://api.github.com/search/repositories?q=topic:forex&sort=stars&order=desc&per_page=15"
curl -s -H "Authorization: token $(cat ~/ghtoken.txt)" \
  "https://api.github.com/repos/{owner}/{repo}"
```

- **优先 `topic:<标签>`**：精确、总数小（`topic:forex` ≈ 2000~3000），结果几乎全相关
- **宽泛关键词 + `stars:>N` 会污染**：`forex trading in:name,description,readme stars:>200` 会把 public-apis、awesome-mac 这类巨型仓库排到前列（README 里提了一嘴就算命中）。`in:readme` 去掉，或改用 `in:name,description`
- **成名项目直接点名搜**，比等检索命中可靠：`vnpy`、`openctp`、`backtrader`、`nautilus trader`、`metatrader5`、`oanda`、`databento`、`ctp`
- 中文项目/国内领域用项目名当检索词（`ctp`、`vnpy`、`tqsdk`）比英文描述词准
- 一次开多组查询（topic + 点名），脚本里循环跑，再合并去重；search API 有速率限制（带 PAT 约 30 次/分钟），批量查询之间留间隔

## 二、star 数不等于质量（必查三项）

拿到候选后逐项取 `/repos/{full_name}`，看：

| 字段 | 判断 |
|------|------|
| `created_at` | 几个月内冲上数万 star → 流量/资本驱动，标为「观察样本」而非「可用方案」 |
| `pushed_at` | 超过一年无提交 → 明确写出停更，不推荐给新项目 |
| `license` | `null` = 未声明，默认保留所有权利，商用前必须提示 |

规则：**报告里每个 star 数字都要配创建时间、最后提交、许可证**。只报 star 的排行榜是不合格的。
把停更项目单列一张表（项目 / 最后提交 / 影响），比在正文里轻描淡写更有用。

## 三、仓库预览图（做报告用）

```
https://opengraph.githubassets.com/1/{owner}/{repo}   → 1200x600 PNG
```

- 该接口**独立限流**，超限返回 42 字节的 `Too many requests`。下载后必须检查文件大小（< 2KB 即失败），带 `-A "Mozilla/5.0"` 与 3~5s 间隔重试
- 下载失败不要静默跳过：少一张卡就是少一个项目
- 这些图直接 base64 内嵌进 HTML 报告，见 `document-generation/references/html-to-pdf-report.md`

## 四、输出纪律

- 采集结果先落盘 JSON（`~/.hermes/cache/scratch/<task>/meta.json`），聚合、排序、去重都在代码里算，不在脑子里数
- 分类计数必须与用户要求的数量对齐后再写报告
- 英文仓库描述翻成中文时：仓库名保留英文原名，官方描述忠实翻译，自己的判断单独一段（用户看这个区分专业度）
- 分类按「实际用途」而非按标签分：通用引擎 / 某市场专用 / 数据源 / 工具链 / 资源索引 / 新兴概念项目

## 五、其它可用端点

- `/repos/{r}/contributors`、`/repos/{r}/releases/latest` — 判断是否只是 star 农场：无 release、无 contributors 基本可排除
- `https://api.github.com/search/code?q=...` — 查具体实现用法（需要有权限的 PAT）
- HTML 搜索页 `https://github.com/search?q=...&type=repositories` — 不需要 token，但要浏览器（无 token 时作降级）
