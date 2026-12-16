# 开源 Deep Research 工具替代方案

> 调研时间：2026-05-30 | 数据来源：GitHub API 实时抓取

## 排名（按 Star 数）

| # | 项目 | ⭐ Stars | 语言 | 核心特点 |
|---|------|---------|------|---------|
| 1 | assafelovic/gpt-researcher | 27,389 | Python | 最成熟的深度调研agent，planner+execution架构，多agent模式，有MCP server，支持本地文档 |
| 2 | dzhng/deep-research | 19,008 | TypeScript | 迭代递归搜索，<500行简洁实现，gpt-researcher在深度调研场景的代码级参考 |
| 3 | Alibaba-NLP/DeepResearch | 18,988 | Python | 通义DeepResearch，自带30B(3B激活)专用模型，benchmark刷榜 |
| 4 | LearningCircuit/local-deep-research | 8,177 | Python | 全本地部署（本地LLM+本地搜索），无API依赖 |

## gpt-researcher 详情

**项目地址**：https://github.com/assafelovic/gpt-researcher

### 架构
```
用户查询 → Planner Agent（拆解为子问题）
               ↓
        Execution Agents（并行搜索每个子问题）
               ↓
        Publisher Agent（聚合 → 生成报告）
```

### 核心能力
- Web调研（聚合20+来源，2000+字报告带引用）
- 本地文档（PDF/TXT/CSV/Excel/Markdown/PPT/Word）
- Deep Research（树状递归探索，depth×breadth，~5min/次，~$0.4/次）
- Multi-Agent（LangGraph/AG2）
- MCP Server（可被Claude Desktop直接调用）
- 图片生成（Gemini Nano Banana嵌入图表）
- Claude Skill：`npx skills add assafelovic/gpt-researcher`
- 导出PDF/Word/Markdown

### 安装方式
| 方式 | 命令 |
|------|------|
| PIP | `pip install gpt-researcher` |
| Docker | `docker-compose up --build` |
| MCP | 走独立仓库 https://github.com/assafelovic/gptr-mcp |

### 与旧 Hermes deep-research skill 对比
| 维度 | 旧 skill | gpt-researcher |
|------|----------|----------------|
| 架构 | 简单递归 | Planner + Execution + Publisher 三阶段并行 |
| 搜索 | 单线程 | 并行的 Execution Agents |
| 本地文档 | ❌ | ✅ PDF/CSV/Excel/PPT等 |
| MCP | ❌ | ✅ 可直接给 Claude 调 |
| 社区 | 孤例 | 27K Star + 2.9K commits + Discord |
