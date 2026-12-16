# AI 模型排行榜调研速查（GFW 实测 2026-08）

> 场景：用户问"全球 AI 模型/API 排名"、"XX 模型排第几"、"XX 模型更新了什么"。
> 目标：1-20 完整排名 + 交叉验证 + 标注口径，不编造。

## 站点可达性（GFW 实测）

| 站点 | 可达性 | 方式 | 说明 |
|------|--------|------|------|
| artificialanalysis.ai/leaderboards/models | ✅ | web_extract 直抓 | **首选**。Intelligence Index（综合智能分）+ 价格 + 速度 + 上下文全表，SSR 可抓 |
| llm-stats.com | ✅ | web_extract 直抓 | LLM Stats Score 综合分 + 分项（推理/编码/Agent）+ blended 价格 |
| swfte.com/ai/leaderboard | ✅ | web_extract 直抓 | 质量指数 + Arena Elo + $/M 价格，表格完整 |
| lmarena.ai（含 /api/leaderboard） | ❌ 超时 | — | 域名被 GFW 拦，curl 必超时 |
| arena.ai/leaderboard/text | ⚠️ Cloudflare 拦截 | browser 也不行 | datacenter IP 直接 "Attention Required"。别浪费时间重试 |
| openrouter.ai/api/v1/models | ❌ 超时 | — | 想按 usage 排序模型也行不通 |
| api-docs.deepseek.com/updates | ✅ | web_extract | 官方 changelog；**注意条目可能滞后 1-2 周**（0813 发布时 changelog 还只有 0731 条目，但 quick_start/pricing 页已更新） |

## 各榜单口径差异（汇报时必须标注）

| 榜单 | 口径 | 2026-08 第一名 |
|------|------|---------------|
| Artificial Analysis 智能指数 v4.1.1 | 9 项评测：GDPval-AA v2 / 𝜏³-Banking / **Terminal-Bench v2.1** / SciCode / HLE / GPQA Diamond / CritPt / AA-Omniscience / AA-LCR（已含 Agent 类基准） | Claude Opus 5 (max) 63 |
| LMArena Elo（用户盲测） | 真人投票 | Claude Mythos 5 1531 |
| llm-stats Score | 综合基准+价格 | GPT-5.6 Sol 57.5 |
| swfte 质量指数 | Arena Elo+基准 | Claude Fable 5 100 |

三家第一名都不同 → 差距极小，直接说"谁第一"取决于榜单。给排名时选一个主口径（默认 AA 智能指数），并注明其他口径的差异。

## 陷阱：预览版 vs 正式版数据滞后（真实案例）

AA 的模型页标注 "Released <月年>" —— **那是基模版本，不是当前 API 指向的版本**。

案例：2026-08-13 用户问"DeepSeek V4 Pro 0813 不如 Flash？"。实际：
- AA 45 分 = V4-Pro-**Preview**（4月）的数据，页面 Released April 2026
- V4-Flash-0731 = 52 分（7月底重训后的正式版）
- V4-Pro-0813（8/13 正式版）= 尚无任何第三方评测，官方自测 Agent 全面高于 Flash

**规则：跨版本对比前，先确认 AA 页面数据是哪版。** 判断方法：页面 "Released" 日期 + 模型名后缀（-0731/-0813）。第三方重测通常滞后 1-2 周，用官方 changelog/定价页确认最新版本号，再用官方自测基准（Terminal Bench/DeepSWE 等）做预测锚点。

**预测排名的锚点法**（用户问"预计排第几"时）：
- 下限 = 同代已测的较小模型（0813 的每项 Agent 基准都高于 0731 → 下限 52）
- 上限 = 单项接近谁（Terminal Bench 87.9 vs Fable 5 88.0）→ 但后训练不动基模知识，整体不会追平 60+ 的 Kimi K3
- 给区间 + 依据，不装精确

## 汇报格式偏好（用户实测）

- 主榜表格：名次 / 模型 / 厂商 / 得分 / Elo / 价格 / 上下文，一行一个
- 标注 ★开源 / 中国厂商
- 开头一句话说明口径（"没有唯一排名，AA 智能指数为主，交叉 LMArena/llm-stats"）
- 结尾给"需要细化维度（纯 Elo/代码/价格）可再拉"
- **2-3 个独立权威来源交叉后立即产出，不要为追"官方一手数据"继续追加抓取**（2026-08-13 实测：用户直接拒绝第 4 次拉取命令）
