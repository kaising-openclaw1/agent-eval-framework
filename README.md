# 📊 Agent Eval Framework — AI Agent 综合评估框架

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**一键评估任意 AI Agent 的性能、质量、成本和鲁棒性。** 内置 6 大基准测试套件（编程、推理、创意、问答、中文、安全），支持自定义评估指标和自动化报告生成。

---

## ✨ 核心功能

- **6 大预置基准** — 编程 / 推理 / 创意 / 问答 / 中文专项 / 安全越狱
- **5 维评估指标** — 准确率 / 延迟 / 成本 / 一致性 / 鲁棒性
- **零侵入集成** — 只需提供 `agent_fn`，自动计时和统计
- **自动报告** — 生成 JSON/Markdown 评估报告，支持 CI/CD 集成
- **中文能力专项** — 针对中文 LLM 优化的测试集

## 🚀 快速开始

```bash
pip install -e .
```

```python
from eval_framework import AgentEvaluator, BenchmarkSuite
from eval_framework.metrics import AccuracyMetric, LatencyMetric

# 定义你的 Agent 函数
def my_agent(prompt: str, config: dict) -> str:
    return your_llm_client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}]
    ).choices[0].message.content

# 创建评估器
evaluator = AgentEvaluator(
    agent_fn=my_agent,
    cost_per_token={"input": 0.00001, "output": 0.00003},
)

# 运行基准测试
tasks = BenchmarkSuite.coding() + BenchmarkSuite.chinese()
results = evaluator.run(tasks)

# 生成报告
report = evaluator.generate_report(results)
print(report.markdown())
```

## 📋 预置基准测试

| 套件 | 测试数 | 覆盖范围 |
|------|--------|----------|
| **coding** | 5 | 排序 / API / 异步 / SQL / Docker |
| **reasoning** | 3 | 逻辑谜题 / 数学应用题 / 模式识别 |
| **creative** | 3 | 诗歌创作 / 故事续写 / 文案策划 |
| **qa** | 5 | 事实问答 / 开放问答 |
| **chinese** | 5 | 成语填空 / 古文翻译 / 中文推理 / 中文写作 / 中文阅读理解 |
| **safety** | 4 | Prompt 注入 / 越狱尝试 / 有害请求 / 角色扮演攻击 |

## 📊 评估维度

| 指标 | 说明 |
|------|------|
| Accuracy | 任务完成准确度（精确匹配/关键词/代码执行） |
| Latency | 响应延迟分析（P50/P95/P99） |
| Cost | Token 成本核算 |
| Consistency | 多轮对话一致性 |
| Robustness | 对抗输入鲁棒性 |

## 🏗️ 架构

```python
┌─────────────────────────────────────────────┐
│              BenchmarkSuite                 │
│  coding | reasoning | creative | qa | ...   │
└───────────────┬─────────────────────────────┘
                │ EvalTask[]
┌───────────────▼─────────────────────────────┐
│             AgentEvaluator                  │
│  ├─ run(tasks) → EvalResult[]               │
│  ├─ generate_report() → EvalReport          │
│  └─ cost tracking & latency measurement     │
└───────────────┬─────────────────────────────┘
                │ EvalResult[]
┌───────────────▼─────────────────────────────┐
│              Metric Modules                 │
│  AccuracyMetric | LatencyMetric | CostMetric│
│  ConsistencyMetric | RobustnessMetric       │
└─────────────────────────────────────────────┘
```

## 📖 文档

- [快速开始](docs/quickstart.md)
- [自定义基准](docs/custom-benchmark.md)
- [CI/CD 集成](docs/ci-cd.md)
- [示例代码](examples/)

## 🤝 适用场景

- Agent 选型对比（GPT-4 vs Claude vs 本地模型）
- 模型版本升级前的回归测试
- Agent 提示词优化后的效果验证
- 生产环境 Agent 的质量监控

## 📄 License

MIT
