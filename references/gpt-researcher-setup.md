# gpt-researcher 深度调研工具 — 安装与配置

> Star 最多的开源深度调研 agent (⭐27,389)
> 官方: https://github.com/assafelovic/gpt-researcher

## 安装

```bash
# 独立 venv (与 Hermes 隔离)
/usr/bin/python3.11 -m venv ~/gpt-researcher-env
source ~/gpt-researcher-env/bin/activate
pip install gpt-researcher
```

## DeepSeek 配置

gpt-researcher 默认用 OpenAI 的 gpt-4o-mini/o3-mini，但不支持自定义 base_url。
通过环境变量切到 DeepSeek（OpenAI 兼容 API）：

```bash
export OPENAI_API_KEY="$(grep DEEPSEEK_API_KEY ~/.hermes/.env | cut -d= -f2)"
export OPENAI_BASE_URL="https://api.deepseek.com/v1"
export FAST_LLM="openai:deepseek-chat"         # 快速搜索
export SMART_LLM="openai:deepseek-v4-flash"     # 深度推理
```

## 使用示例

```python
import asyncio
from gpt_researcher import GPTResearcher

async def main():
    researcher = GPTResearcher(
        query="调研主题",
        report_type="research_report",   # research_report | deep_report | summary_report
        report_source="web",             # web | local | hybrid
        tone="objective",
        max_subtopics=5,
    )
    result = await researcher.conduct_research()
    report = await researcher.write_report()
    with open("report.md", "w") as f:
        f.write(report)

asyncio.run(main())
```

## 注意事项

- DeepSeek 上下文窗口有限，超长报告可能截断
- 需要 Tavily API Key 做搜索后端（已有配置）
- gpt-researcher 自带多 agent 模式（LangGraph + AG2），适合复杂调研
- 有独立 MCP 服务 `gptr-mcp`，可接到 Hermes 直接用
- 内置 Deep Research 树状递归模式，depth/breadth 可配
- 与 search-sop 配合：Tavily 搜索部分可以用 gpt-researcher 替代，但国内中文搜索仍需 hermes_search
