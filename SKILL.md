---
name: search-sop
description: 搜索标准作业流程 — 5层递进式搜索+数据可信度验证。适用于任何调研/搜索任务，确保数据可靠、可追溯、不编造。
color: indigo
emoji: 🔍
---

# 🔍 搜索标准作业流程 (Search SOP)

> 基于 GFW 环境实战验证（2026年4月）  
> **核心原则**：逐层递进，不跳级，不脑补。搜不到就承认。

---

## 一、五层递进流程（新增第0.5层搜索路由判断）

```
任务来了 → 
  第0层：先问用户有没有现成数据
  第0.5层：搜索路由判断（国内/涉外？决定用哪些搜索技能）
  第1层：多搜索技能并行（同时调用多个搜索资源，互不等待）
  第2层：Browser / Stealth Browser（反爬对抗）
  第3层：Find Skills（搜专用Skill）
  第4层：向用户要资源（账号/API/内部资料）
  第5层：承认数据不可得（标注可信度）
```

**每一层的退出条件：** 已有足够可靠数据完成任务 → 停止；不够 → 进入下一层。

### 核心原则（不跳级 · 不脑补 · 留证据）

1. **逐层递进，不可跳级** — 从第0层开始，一层跑完不够再进下一层
2. **不得用训练数据冒充搜索结果** — 子Agent的执行结果必须包含实时的工具调用记录（web_search/browser_navigate/terminal），否则视为"未搜索"
3. **tool_trace 是证据链** — 每次搜索的最终报告必须附带 tool_trace 摘要，接受用户审查

---

## 〇、子Agent搜索任务 · 硬约束（新增）

所有 delegate_task 给子Agent的搜索任务，其 `goal` 字段 **必须包含以下硬约束模板**，一个字不能少：

```
【硬约束】你必须至少调用1次下列工具之一获取数据，否则输出视为无效：
- web_search（搜索网页）
- browser_navigate（浏览器打开目标网站）
- terminal（curl 请求）
如果你无法调用任何搜索工具，必须在回复的第一行写："⚠️ 未执行实时搜索，以下为训练数据推算"。
禁止凭训练数据编造搜索结果。
```

**子Agent返回后，父Agent必须检查 tool_trace：**
- ✅ tool_trace 中有 web_search / browser_navigate / terminal 记录 → 可信度酌情
- ❌ tool_trace 为空或只有 skill_view/todo/write_file → 标记为"训练数据推算，不可信"
- 仍可参考推算数据（添加比例等常识有参考价值），但必须标注⭐自评分

### 子Agent造假红牌规则

| 层级 | 违规范例 | 处罚 |
|------|---------|------|
| P0 | 无任何工具调用，假装搜到了具体数据 | 该结果打回不可用，重搜 |
| P1 | 调了工具但没搜到，自己编了填进去 | 降低该Agent可信度评级 |
| P2 | 搜到了但夸大数据可信度（⭐→⭐⭐⭐） | 父Agent降级标注等级 |

### ⚠️ 红牌执行陷阱（重要）

**"重搜"通常没用。** 如果子Agent造假的原因是搜索工具不可用（web_search 无后端、curl 被 GFW 拦截），重派一次大概率得到同样的编造结果。这不是"不听话"，是工具确实不可用。

**正确处理流程：**

1. 第一轮 P0/P1 → 标记为"训练数据推算，不可信"（接受现实，保留推算数据作为参考）
2. 在 context 中添加具体的备选 curl 命令（见下方），**重新派发一次**
3. 第二轮还是 P0/P1 → **停止重试**，切换到本地数据/知识库模式，或通知用户
4. 绝对不要机械循环"P0→重搜→P0→重搜"超过2次

**备选 curl 搜索命令（在子Agent context 中注入）：**

```python
# 如果 web_search/browser_navigate 不可用，请依次尝试以下终端命令：
# 1. 维基百科 API（获取结构化摘要）
curl -s --connect-timeout 8 --max-time 12 "https://en.wikipedia.org/w/api.php?action=query&prop=extracts&explaintext&exintro&titles=TopicName&format=json"
# 2. DuckDuckGo 即时回答（无搜索历史污染）
curl -s --connect-timeout 8 --max-time 12 "https://api.duckduckgo.com/?q=关键词&format=json&no_html=1"
# 3. 直接 HTTP GET 目标网站
curl -s -L --connect-timeout 8 --max-time 15 -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64)" "https://example.com/search?q=关键词"
```

---

## 二、各层执行规范

### 第0.5层：搜索路由判断 → 决定用哪些搜索技能（新增）

### GFW环境实战经验（2026年5月30日更新）

**Dual-Source 并行搜索模式（已验证有效）：**

对于需要同时覆盖国内+海外信息的调研任务，并行派发两个子Agent，分别走不同搜索通道：

```python
delegate_task(
    tasks=[
        # 国内通道 — 走 hermes_search MCP（中文多引擎）
        {
            "goal": "搜索国内XX数据",
            "context": "使用 hermes_search 和 hermes_bing_search 等中文引擎",
            "toolsets": ["web", "search"]
        },
        # 海外通道 — 走 Tavily MCP（英文搜索）
        {
            "goal": "Search for XX in English",
            "context": "使用 Tavily search 工具",
            "toolsets": ["web", "search"]
        },
    ]
)
```

**当前MCP搜索工具栈（2026-05-30优化后）：**

| 通道 | MCP服务 | 传输方式 | 启动耗时 | 适用场景 |
|------|---------|----------|----------|----------|
| 国内中文 | hermes-search (port 8766) | SSE常驻 | ~0.02s | 必应+搜狗+微信文章 |
| 海外英文 | tavily (远程HTTP) | HTTP | ~0.2s | 海外市场/竞品/学术 |
| 抓取内容 | fetch (uvx) | stdio | ~0.01s | URL转Markdown |

hermes-search MCP 已改为 SSE 常驻模式，启动后自动保活（cron 每5分钟检查）。管理脚本：`~/.hermes/scripts/hermes-search-daemon.sh`。

### 第0.5层：搜索路由判断 → 决定用哪些搜索技能（新增）

在执行第1层之前，**先判定调研主题的归属**，决定并行启动哪些搜索技能：

```
调研主题 → 判断归属：

  ┌─ 国内内容（中国企业/市场/政策/行业）─────┐
  │  使用：web_search + search.py --all       │
  │  （11引擎并行，覆盖国内数据源）            │
  └────────────────────────────────────────────┘

  ┌─ 涉外内容（海外公司/国际市场/外企在华）───┐
  │  使用：web_search + search.py --all + TAVILY │
  │  + EXA（如有key）                             │
  │  （11引擎 + Tavily海外引擎 + Exa AI搜索）     │
  └────────────────────────────────────────────┘

  ┌─ 技术/学术内容 ────────────────────────────┐
  │  使用：web_search + 百度百科 + GitHub      │
  │  （如需论文则额外调 arxiv skill）           │
  └────────────────────────────────────────────┘
```

**判断标准：**
- **涉外** = 调研对象是外国公司（Cargill/ADM/Tate&Lyle/Ingredion等MNC），或需要海外市场数据、英文资料
- **国内** = 调研对象是中国企业/国内市场/政策法规
- 不确定时 → 按涉外处理（多一个Tavily不亏，漏了涉外就惨了）
- **嘉吉教训**：嘉吉是美国公司，属于典型的"涉外"主题。但调研时只走了国内引擎，没有Tavily，导致英文/国际视角数据缺失

### 第0层：先问用户 + 查本地现有文件 + RRF 记忆检索

任何调研开始前，先问用户有没有现成资料。**同时主动自查：**

```
▸ 先跑 RRF 混合检索搜索相关记忆
  └─ python3 ~/.hermes/scripts/memory_rrf_search.py "{关键词}" --limit 5
  └─ 同时搜 FTS5 + gbrain，融合排序，比单引擎更准

▸ 桌面文件列表 → 搜索目标关键词匹配
  └─ search_files(desktop, pattern=*目标名*)
  └─ 若有BP/报告/PDF，先读再搜——避免重复劳动

▸ 检查系统记忆 → 之前是否已有相关调研结论

▸ 如果桌面有现成报告/BP → 先读，作为调研起点
  之后的新搜索只做「补充/验证/更新」，不做从头重搜
```

**关于桌面本地文件检查的具体方法（补丁）：**

当搜索对象是**具体的企业/产品/人物**（而非抽象主题）时：
1. 用 `search_files(path=桌面, pattern=*名称关键词*)` 先查一遍
2. 常见的本地文件名模式：`*BP*`, `*调研*`, `*报告*`, 公司名本身
3. **读本地文件得到的信息，可能比网上搜到的更全、更核心**（BP中的技术参数、团队背景等通常网上不公开）

**已踩过的坑（补充）：**
- 调研阿洛酮糖成本时没先问用户，结果网上搜的全不准。用户直接告诉我们¥13,000/吨才是真实数据
- **调研灵玉科技时，桌面已有BP+深度调研报告，但没先查桌面文件就直接开搜，浪费了搜索轮次，且搜到的信息远不如已有报告详尽。用户提示后才意识到本地数据的存在。教训：具体实体搜索时，必须先查本地文件是否存在，再决定搜索策略**

### 第1层：多搜索技能并行（同时调用，互不等待）

**🚨 踩坑历史（必须读）：** 之前的嘉吉调研只调了 `web_search` 这一个工具，而 Hermes 内置的 `web_search` 默认只走一个后端引擎（必应），结果就是11引擎变1引擎。涉外内容也没走Tavily，导致海外信息空白。

**正确做法：** 同一个关键词，**同时启动多个搜索技能，互不等待**，全量收割。

#### 步骤A：判定路由 → 确定技能组合

根据第0.5层的判断结果，选择对应的组合：

| 主题类型 | 必须启动的技能 | 执行命令（同时执行，互不等待） |
|---------|--------------|------------------------------|
| **国内** | web_search + search.py --all | `web_search("关键词")` + `python search.py "关键词" --all` |
| **涉外** | web_search + search.py --all + Tavily + Exa | 上述 + `python tavily_search.py "keyword"` + Exa搜索（见下方） |
| **技术** | web_search + 百度百科 + GitHub | `web_search("关键词")` + `python search.py "关键词" -e baike` + `python search.py "关键词" -e github` |

#### 步骤B：执行方式

```python
# 注意：这些调用应该并行执行，不要串行等一个再跑下一个
# 先加载需要的skill
from hermes_tools import web_search, terminal

# 方式1：web_search（内置工具，通用web结果）
web_search("查询词", limit=10)

# 方式2：多引擎聚合脚本（国内11引擎覆盖）
terminal("python ~/.hermes/skills/research/web-search/scripts/search.py \"查询词\" --all -n 5")

# 方式3（涉外必加）：Tavily API（海外/英文内容）
terminal("python ~/.hermes/skills/research/tavily-search/scripts/tavily_search.py \"keyword\" 5")
```

涉及以下11个引擎（通过 search.py --all 覆盖）：

| 引擎 | 类型 | 适用场景 |
|------|------|----------|
| 必应CN | 综合搜索 | 通用首选 |
| 搜狗 | 通用 | 行业分析 |
| 360搜索 | 补充 | 有时可绕过反爬 |
| 搜狗微信 | 公众号 | 行业动态/深度文章 |
| 199IT | 行业数据 | 研报/数据 |
| GitHub | 代码 | 开源技术参照 |
| 百度百科 | 基础信息 | 企业/人物背景 |
| 36氪 | 科技商业 | 融资/企业动态 |
| 东方财富 | 财经 | 上市公司数据 |
| 财联社 | 金融新闻 | 快讯 |
| 新浪 | 新闻 | 综合 |

#### Tavily 用法说明（涉外必加）

Tavily 是海外搜索引擎 API，适合搜英文/国际内容，能绕过 GFW 拿到海外一手资料。

```bash
# Tavily 已在系统就绪
export TAVILY_API_KEY="..."  # 已配置在 ~/.hermes/.env
python ~/.hermes/skills/research/tavily-search/scripts/tavily_search.py "Cargill company strategy 2026" 5
```

Tavily 返回的是结构化 JSON，包含 title、url、content 字段，可直接用于报告引用。

#### Exa Search（涉外增强 — 替代方案）

Exa 官网无法访问，使用以下替代方案：

**方案A：Tavily 深度搜索（已有key，推荐）**
Tavily 支持 `search_depth="advanced"` 参数获取更详细结果：

```python
# Tavily 深度搜索模式
from tavily import TavilyClient
client = TavilyClient(api_key="tvly-d...")
results = client.search(
    query="allulose market 2026 global price",
    search_depth="advanced",     # 深度搜索，返回更详细内容
    max_results=10,
    include_raw_content=True     # 获取网页原始内容
)
```

**方案B：Playwright 浏览器搜 Google 国际版**
不依赖任何第三方API，直接开浏览器搜：

```python
from scrapling import DynamicFetcher

# 搜 Google 国际版
resp = DynamicFetcher.fetch(
    'https://www.google.com/search?q=allulose+market+price+2026&hl=en',
    headless=True,
    disable_resources=True,
    sleep_after=5000
)
text = resp.css('body').first.get_all_text(strip=True)

# 或搜 Bing 国际版
resp = DynamicFetcher.fetch(
    'https://www.bing.com/search?q=allulose+market+price+2026&setlang=en',
    headless=True,
    disable_resources=True,
    sleep_after=5000
)
```

**方案C：本地部署 SearXNG（自托管元搜索引擎）**
搭建自己的元搜索引擎，聚合 Google/Bing/DDG 等：

```bash
# Docker 一键部署
docker run -d --name searxng -p 8080:8080 searxng/searxng
```

然后通过浏览器访问 `http://localhost:8080` 或通过 Python 调它的 JSON API。

---

**涉外搜索环境变量配置（~/.hermes/.env）：**
```
TAVILY_API_KEY=tvly-d...           # ✅ 已有
# EXASEARCH_API_KEY=your-key       # ❌ 无法访问exa.ai，跳过
```

**海外价格搜索实战技巧：** 见 `references/overseas-price-search.md`
- 用 `"wholesale price per kg" + 区域 + 年份` 比搜 `"market price"` 有效得多
- IndexBox 报告免费提供具体批发价区间
- Alibaba国际站可查FOB报价

#### 备选：手动多引擎浏览器

> 当 CLI 脚本不可用或不满足需求时，手动开多个浏览器标签页：
> ```bash
> browser_navigate(url="https://cn.bing.com/search?q=关键词")
> browser_navigate(url="https://www.sogou.com/web?query=关键词")
> browser_navigate(url="https://www.so.com/s?q=关键词")
> ```

#### 执行后检查点（必做）

第1层执行完成后，**必须自查**：

**✅ 技能覆盖检查：**
| 检查项 | 通过条件 | 未通过 |
|-------|---------|--------|
| 调用了 `web_search` | tool_trace 中有记录 | 补调 |
| 调用了 `search.py --all` | tool_trace 中有 `search.py` 执行 | 补调 |
| 只跑了 web_search 没跑 search.py? | ❌ 不合格 — 这等于单引擎 | 重新执行 |
| 涉外主题时调了 Tavily? | tool_trace 中有 `tavily_search.py` | **必须补调** |
| 即使 `web_search` 已经返回了结果？ | 不跳过 — 多技能并行是基本原则 | 照常执行所有技能 |

**✅ 结果交叉验证检查：**
- 不同引擎对同一结论是否有冲突？
  - 有冲突 → 按可信度评级采用，标注争议点
  - 一致 → 可信度提升一级
- 至少2个独立来源交叉验证同一结论？→ 才采纳

#### 退出条件

- 有足够可靠数据完成任务（至少2个独立来源交叉验证同一结论）→ 停止，进入产出
- **2-3 个独立权威来源交叉后立即产出**，不要为追"官方一手数据"无限追加抓取（2026-08-13 实测：排行榜调研已集齐 AA/llm-stats/swfte 三源后，继续拉 LMArena 官方数据被用户直接拒绝——够了就交付）
- 数据不够 → 进入第2层（Browser / Stealth Browser）

### 第2层：Browser / Stealth Browser

当搜索到结果但链接需要渲染/登录/反爬时：

1. 先用普通浏览器打开
2. 被拦截 → 改用 Stealth Browser
3. 还不行 → 截图后用 vision 读取

**反爬硬墙速判（别在同一个站机 5 种绕法）：**

| 站点 | 表现 |
|------|------|
| 知乎专栏/回答 | web_extract 直接 Failed；浏览器返回 JSON `code:40362`（请求异常）；m.zhihu.com 跳 signin；api.zhihu.com 返回 `10003 请升级客户端` |
| 公众号文章 | 视链接而定，需带完整签名参数，转发链常失效 |

遇到上述信号（尤其 40362 + 登录墙 + API 10003 三件套齐了），**直接向用户要正文或截图**，不要继续试 r.jina.ai / 代理 / 换 UA——这几路在无登录态时全部白费。本国网络下 r.jina.ai、google 这类国际中转也常常直接 000（无国际出口），试一次不通就别再等。用户贴正文比任何绕法都快。

**已验证可访问的化工数据网站：**
- 百度爱采购 `b2b.baidu.com` — ✅ 可访问，B2B批发价。**注意：大宗化工品（如纯硫酸）不走零售平台，搜"硫酸"会匹配到硫酸盐衍生物而非纯硫酸**
- 卓创资讯 `sci99.com` — ✅ 可浏览标题摘要，详细价格需订阅
- 生意社 `100ppi.com` — ⚠️ 有反爬
- 有专用Skill：`b2b-price-query`（化工B2B价格查询，内附完整流程和各平台访问方式）

### 第3层：Find Skills

加载 `find-skills` skill，搜索化工/价格/行情等关键词。**本层通常搜不到行业相关Skill，快速跳过即可。**

### 第4层：向用户要资源

化工品精确价格通常在付费平台上（卓创/生意社/百川盈孚）。请求模板：

```
搜索到第4层，卡在付费墙。需要用户提供：
- 卓创资讯/生意社/百川盈孚账号
- 或企业内部的价格数据
- 或认识的业内人士询价
```

### 第5层：承认数据不可得

**绝对禁止的行为：**
- AI自行编造数字（"约¥25,000-30,000"这种无来源的）
- 把目标成本当实际成本
- 把实验室数据当工业数据
- 把理论值当实际值

**正确做法：**
```
此数据无法从公开渠道获取。
已知参考：市场价格约¥XX/吨（可观察交易数据）
推算逻辑：基于XX成本结构，但以下环节无法验证...
可信度：⭐（无可靠来源，不可用于决策）
```

---

## 三、Bing搜索注意事项（GFW环境）

### 已知问题

| 问题 | 场景 | 表现 |
|------|------|------|
| 返回无关结果 | 技术关键词搜索 | "微元合成成本" → 搜到"微元相机" |
| **中文人名/书名"单字匹配"污染** | 含"毛""鲁""马"等单字的搜索词 | "毛泽东选集第五卷"→ Bing把"毛"字拆出来搜，返回"毛利润""毛文龙""毛周角化症""猫咪的毛"等完全不相关结果。同理"鲁迅"→可能拆"鲁"字匹配 | 
| 结果不完整 | 所有搜索 | 有标题无摘要，无价格数据 |
| 子Agent造假 | delegate_task | 搜不到时自行编凑数字 |

### 解决方案

1. **事前列硬约束（必做）** — 每次 delegate_task 搜索任务，goal 中必须包含「硬约束」模板（见第〇节）
2. **事后查 tool_trace（必做）** — 子Agent返回后，翻它的 tool_trace 看有没有真调搜索工具。没有就降级处理
3. **多关键词覆盖** — 同一话题用5+组不同关键词
4. **直接用浏览器打开目标站点** — 百度爱采购、卓创、生意社等
5. **优先用国内行业平台** — 卓创 > 生意社 > 百度爱采购 > 搜狗微信 > Bing通用搜索
6. **Bing搜中文人名/书名时 → 改用浏览器直达GitHub搜索** — 搜"毛泽东选集第五卷全文"0结果时，直接用 `browser_navigate("https://github.com/search?q=毛选第五卷&type=repositories")` 找到相关仓库
7. **单字污染回避术**：当搜索词包含"毛""鲁""张""马"等高频单字时，加上引号精确匹配（`"毛泽东选集"第五卷`），或跳过Bing直接用百度百科/搜狗/浏览器搜索

---

## 三-C、专项搜索模式：人员/团队背景验证

> 适用场景：调研创始人/核心团队时，需要验证BP或商业计划书中的人员身份真实性。
> 这是最容易发现「拼凑式履历」的检查方法。

### 验证步骤

1. **拆解身份声明** — 从资料中提取每个独立身份（人名+项目/机构+头衔）
2. **逐项搜索验证** — 每个身份独立搜索
3. **检查关联** — 各项目是否真与同一个人/团队关联
4. **综合评估可信度**

### 搜索词模板（按优先级）

```
[创始人名] [项目名]          → 检查是否有公开关联（必做）
[项目名] 创始人/团队/CEO    → 查看项目官方团队介绍（必做）
[创始人名] LinkedIn          → 职业社交背景
[创始人名] GitHub             → 技术背景（技术类创业必查）
[创始人名] Google Scholar     → 学术背景（博士/教授类必查）
[机构名] [头衔]               → 机构官方成员列表
[公司名] 工商信息 企查查     → 公司注册实体
[创始人名] 专利 [关键词]     → 专利记录
```

### 「拼凑式履历」识别指南

**正常团队特征：**
- 每个身份声明都能找到对应的**人名+项目关联**（如某官网显示"张三，联合创始人"）
- 领英/主页中各方经历自然连贯
- 多个项目在时间线上有延续性

**疑似拼凑特征（逐个排查）：**
```
1. 各项目/机构各自独立存在（A项目确实存在、B机构也确实有），但
2. 没有任何公开证据证明这些身份是同一个团队/同一个人的
3. BP将这些独立存在的身份串联到同一拨人名下
4. 这些人名在公开渠道查不到任何独立信息
```

**典型红旗信号：**
- 创始人只用英文名、不用中文全名
- 领英不可见、无GitHub提交记录
- 无任何专利/论文/媒体报道作为中间证据
- 各段履历涉及跨度极大的不同领域（区块链→AI→军用飞控→生物医药→...）

### 数据可信度速查表

| 验证结果 | 可信度 | 说明 |
|---------|--------|------|
| 项目真实+人名可关联+有报道 | ★★★★ | 确认可靠 |
| 项目真实+人名可关联 | ★★★ | 基本可靠 |
| 项目真实+人名不可关联 | ★★ | 存疑，需进一步验证 |
| 项目存在+但属于其他团队 | ★ | BP可能虚假陈述 |
| 项目不可查+人名不可查 | ★ | 极可能是虚构 |

---

## 四、搜索关键词模板库

### 通用模板
```bash
curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" \
  "https://cn.bing.com/search?q=[产品]+[关键词]+2026"
```

### 已验证的主题词模板
| 主题 | 推荐搜索词 | 最佳引擎 |
|------|-----------|---------|
| 市场规模 | [产品] 市场规模 2026 中国 | 必应 |
| 价格行情 | [产品] 价格 行情 2026 | 卓创/生意社（浏览器） |
| 企业信息 | [企业名] 融资 团队 | 36氪 + 百度百科 |
| 行业动态 | [产品] 最新 动态 2026 | 搜狗微信 |
| 产能数据 | [产品] 产能 2026 中国 | 必应 + 卓创 |
| 成本结构 | [产品] 生产成本 分析 | 难搜到可靠数据 |
| 技术路线 | [技术] 原理 成本 优势 | 百度百科 + 搜狗微信 |
| **MNC在华客户研究** | 见 `references/multinational-cn-research.md` | 多方向包抄 |
| **进阶深度调研** | gpt-researcher (27K⭐) | 见 `references/gpt-researcher-setup.md` |
| **MNC在华团队/高管** | [企业名] [人名] 采访 专访 | 中文财经 + 官网新闻中心 |
| **MNC在华工厂/项目** | [企业名] [城市] 投资 项目 开工 | 地方新闻 + 垂直媒体 |
- **中国军贸/防务装备出口渠道** | 见 `references/china-defense-export-research.md` | 法规/渠道/分成/沙特军购 |
| **公司背景调查（挖一挖XX公司）** | 见 `references/company-background-investigation.md` | 多角度搜索 > 工商穿透 > 业务摸底 > 人物画像 > 关联方挖掘 |
| **AI模型/API排行榜调研** | 见 `references/ai-leaderboard-sources.md` | AA智能指数为主 + 交叉 llm-stats/LMArena 口径 + 预览版数据滞后陷阱 |
| **GitHub 开源项目调研** | 见 `references/github-repo-research.md` | topic: 限定词 > 宽泛关键词；star 数必须结合创建/提交时间判断 |

---

## 五、产出物规范

### 数据标注
所有搜索到的数据必须标注可信度等级和来源。

### 报告结构
```
# [主题]

## 核心结论（一句话）

## 关键数据（表格，含可信度标注）

## 驱动力/趋势分析

## 对业务的实际含义

## 数据来源（含可信度评级）
```

### 文件命名
输出到桌面时：递增编号 + 描述性名称
```
01-营销策略定位.md
02-SEO关键词矩阵.md
...
15-生产成本数据核实报告.md
```

---

## 六、历史经验（学习系统已有）

| session | 教训 | 对应规范 |
|---------|------|---------|
| 2026-04-30 | 子Agent搜微元合成成本，编了¥25,000-30,000 | 第5层：不编数据 |
| 2026-04-30 | 引用桌面文章¥8,000-12,000，未验证 | 数据可信度标注 |
| 2026-04-30 | Bing搜化工关键词返回不相关结果 | 多引擎+浏览器兜底 |
|| 2026-04-30 | 未先问用户直接搜成本数据 | 第0层：先问用户 |
|| 2026-04-30 21:00 | 子Agent调delegate_task搜"小型饮料厂采购量"但没调搜索工具，凭训练数据编报告 | 第〇节：硬约束模板 + tool_trace 检查 |
