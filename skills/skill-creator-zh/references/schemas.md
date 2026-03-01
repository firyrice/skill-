# JSON 模式

本文档定义了 skill-creator 使用的 JSON 模式。

---

## evals.json

定义技能的评估。位于技能目录中的 `evals/evals.json`。

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "用户的示例提示",
      "expected_output": "预期结果的描述",
      "files": ["evals/files/sample1.pdf"],
      "expectations": [
        "输出包含 X",
        "技能使用了脚本 Y"
      ]
    }
  ]
}
```

**字段：**
- `skill_name`：与技能前言匹配的名称
- `evals[].id`：唯一整数标识符
- `evals[].prompt`：要执行的任务
- `evals[].expected_output`：成功的人类可读描述
- `evals[].files`：输入文件路径的可选列表（相对于技能根）
- `evals[].expectations`：可验证陈述列表

---

## history.json

跟踪改进模式中的版本进展。位于工作区根目录。

```json
{
  "started_at": "2026-01-15T10:30:00Z",
  "skill_name": "pdf",
  "current_best": "v2",
  "iterations": [
    {
      "version": "v0",
      "parent": null,
      "expectation_pass_rate": 0.65,
      "grading_result": "baseline",
      "is_current_best": false
    },
    {
      "version": "v1",
      "parent": "v0",
      "expectation_pass_rate": 0.75,
      "grading_result": "won",
      "is_current_best": false
    },
    {
      "version": "v2",
      "parent": "v1",
      "expectation_pass_rate": 0.85,
      "grading_result": "won",
      "is_current_best": true
    }
  ]
}
```

**字段：**
- `started_at`：改进开始时的 ISO 时间戳
- `skill_name`：正在改进的技能名称
- `current_best`：最佳执行者的版本标识符
- `iterations[].version`：版本标识符（v0、v1、...）
- `iterations[].parent`：派生自的父版本
- `iterations[].expectation_pass_rate`：评分的通过率
- `iterations[].grading_result`："baseline"、"won"、"lost" 或 "tie"
- `iterations[].is_current_best`：这是否是当前最佳版本

---

## grading.json

评分代理的输出。位于 `<run-dir>/grading.json`。

```json
{
  "expectations": [
    {
      "text": "输出包含名称 'John Smith'",
      "passed": true,
      "evidence": "在记录步骤 3 中找到：'提取的名称：John Smith, Sarah Johnson'"
    },
    {
      "text": "电子表格在单元格 B10 中有一个 SUM 公式",
      "passed": false,
      "evidence": "没有创建电子表格。输出是一个文本文件。"
    }
  ],
  "summary": {
    "passed": 2,
    "failed": 1,
    "total": 3,
    "pass_rate": 0.67
  },
  "execution_metrics": {
    "tool_calls": {
      "Read": 5,
      "Write": 2,
      "Bash": 8
    },
    "total_tool_calls": 15,
    "total_steps": 6,
    "errors_encountered": 0,
    "output_chars": 12450,
    "transcript_chars": 3200
  },
  "timing": {
    "executor_duration_seconds": 165.0,
    "grader_duration_seconds": 26.0,
    "total_duration_seconds": 191.0
  },
  "claims": [
    {
      "claim": "表单有 12 个可填写字段",
      "type": "factual",
      "verified": true,
      "evidence": "在 field_info.json 中计数了 12 个字段"
    }
  ],
  "user_notes_summary": {
    "uncertainties": ["使用了 2023 年的数据，可能已过时"],
    "needs_review": [],
    "workarounds": ["对于不可填写的字段回退到文本覆盖"]
  },
  "eval_feedback": {
    "suggestions": [
      {
        "assertion": "输出包含名称 'John Smith'",
        "reason": "提到该名称的虚构文档也会通过"
      }
    ],
    "overall": "断言检查存在但不检查正确性。"
  }
}
```

**字段：**
- `expectations[]`：带证据的评分期望
- `summary`：聚合通过/失败计数
- `execution_metrics`：工具使用和输出大小（来自执行器的 metrics.json）
- `timing`：挂钟时间（来自 timing.json）
- `claims`：从输出中提取和验证的声明
- `user_notes_summary`：执行器标记的问题
- `eval_feedback`：（可选）评估的改进建议，仅在评分者识别出值得提出的问题时存在

---

## metrics.json

执行器代理的输出。位于 `<run-dir>/outputs/metrics.json`。

```json
{
  "tool_calls": {
    "Read": 5,
    "Write": 2,
    "Bash": 8,
    "Edit": 1,
    "Glob": 2,
    "Grep": 0
  },
  "total_tool_calls": 18,
  "total_steps": 6,
  "files_created": ["filled_form.pdf", "field_values.json"],
  "errors_encountered": 0,
  "output_chars": 12450,
  "transcript_chars": 3200
}
```

**字段：**
- `tool_calls`：每种工具类型的计数
- `total_tool_calls`：所有工具调用的总和
- `total_steps`：主要执行步骤数
- `files_created`：创建的输出文件列表
- `errors_encountered`：执行期间的错误数
- `output_chars`：输出文件的总字符数
- `transcript_chars`：记录的字符数

---

## timing.json

运行的挂钟时间。位于 `<run-dir>/timing.json`。

**如何捕获：**当子代理任务完成时，任务通知包含 `total_tokens` 和 `duration_ms`。立即保存这些——它们不会在其他地方持久化，事后无法恢复。

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3,
  "executor_start": "2026-01-15T10:30:00Z",
  "executor_end": "2026-01-15T10:32:45Z",
  "executor_duration_seconds": 165.0,
  "grader_start": "2026-01-15T10:32:46Z",
  "grader_end": "2026-01-15T10:33:12Z",
  "grader_duration_seconds": 26.0
}
```

---

## benchmark.json

基准模式的输出。位于 `benchmarks/<timestamp>/benchmark.json`。

```json
{
  "metadata": {
    "skill_name": "pdf",
    "skill_path": "/path/to/pdf",
    "executor_model": "claude-sonnet-4-20250514",
    "analyzer_model": "most-capable-model",
    "timestamp": "2026-01-15T10:30:00Z",
    "evals_run": [1, 2, 3],
    "runs_per_configuration": 3
  },

  "runs": [
    {
      "eval_id": 1,
      "eval_name": "Ocean",
      "configuration": "with_skill",
      "run_number": 1,
      "result": {
        "pass_rate": 0.85,
        "passed": 6,
        "failed": 1,
        "total": 7,
        "time_seconds": 42.5,
        "tokens": 3800,
        "tool_calls": 18,
        "errors": 0
      },
      "expectations": [
        {"text": "...", "passed": true, "evidence": "..."}
      ],
      "notes": [
        "使用了 2023 年的数据，可能已过时",
        "对于不可填写的字段回退到文本覆盖"
      ]
    }
  ],

  "run_summary": {
    "with_skill": {
      "pass_rate": {"mean": 0.85, "stddev": 0.05, "min": 0.80, "max": 0.90},
      "time_seconds": {"mean": 45.0, "stddev": 12.0, "min": 32.0, "max": 58.0},
      "tokens": {"mean": 3800, "stddev": 400, "min": 3200, "max": 4100}
    },
    "without_skill": {
      "pass_rate": {"mean": 0.35, "stddev": 0.08, "min": 0.28, "max": 0.45},
      "time_seconds": {"mean": 32.0, "stddev": 8.0, "min": 24.0, "max": 42.0},
      "tokens": {"mean": 2100, "stddev": 300, "min": 1800, "max": 2500}
    },
    "delta": {
      "pass_rate": "+0.50",
      "time_seconds": "+13.0",
      "tokens": "+1700"
    }
  },

  "notes": [
    "断言'输出是 PDF 文件'在两个配置中都 100% 通过 - 可能无法区分技能价值",
    "评估 3 显示高方差（50% ± 40%）- 可能不稳定或依赖于模型",
    "不使用技能的运行在表提取期望上始终失败",
    "技能增加 13 秒平均执行时间但将通过率提高 50%"
  ]
}
```

**字段：**
- `metadata`：关于基准运行的信息
  - `skill_name`：技能名称
  - `timestamp`：基准运行时间
  - `evals_run`：评估名称或 ID 列表
  - `runs_per_configuration`：每个配置的运行次数（例如 3）
- `runs[]`：单个运行结果
  - `eval_id`：数字评估标识符
  - `eval_name`：人类可读的评估名称（在查看器中用作部分标题）
  - `configuration`：必须是 `"with_skill"` 或 `"without_skill"`（查看器使用这个确切的字符串进行分组和颜色编码）
  - `run_number`：整数运行编号（1、2、3...）
  - `result`：嵌套对象，包含 `pass_rate`、`passed`、`total`、`time_seconds`、`tokens`、`errors`
- `run_summary`：每个配置的统计聚合
  - `with_skill` / `without_skill`：每个都包含带有 `mean` 和 `stddev` 字段的 `pass_rate`、`time_seconds`、`tokens` 对象
  - `delta`：差异字符串，如 `"+0.50"`、`"+13.0"`、`"+1700"`
- `notes`：分析器的自由形式观察

**重要：**查看器精确读取这些字段名称。使用 `config` 而不是 `configuration`，或将 `pass_rate` 放在运行的顶层而不是嵌套在 `result` 下，将导致查看器显示空/零值。在手动生成 benchmark.json 时始终参考此模式。

---

## comparison.json

盲比较器的输出。位于 `<grading-dir>/comparison-N.json`。

```json
{
  "winner": "A",
  "reasoning": "输出 A 提供了具有适当格式和所有必需字段的完整解决方案。输出 B 缺少日期字段并且格式不一致。",
  "rubric": {
    "A": {
      "content": {
        "correctness": 5,
        "completeness": 5,
        "accuracy": 4
      },
      "structure": {
        "organization": 4,
        "formatting": 5,
        "usability": 4
      },
      "content_score": 4.7,
      "structure_score": 4.3,
      "overall_score": 9.0
    },
    "B": {
      "content": {
        "correctness": 3,
        "completeness": 2,
        "accuracy": 3
      },
      "structure": {
        "organization": 3,
        "formatting": 2,
        "usability": 3
      },
      "content_score": 2.7,
      "structure_score": 2.7,
      "overall_score": 5.4
    }
  },
  "output_quality": {
    "A": {
      "score": 9,
      "strengths": ["完整的解决方案", "格式良好", "所有字段都存在"],
      "weaknesses": ["标题中的次要样式不一致"]
    },
    "B": {
      "score": 5,
      "strengths": ["可读输出", "正确的基本结构"],
      "weaknesses": ["缺少日期字段", "格式不一致", "部分数据提取"]
    }
  },
  "expectation_results": {
    "A": {
      "passed": 4,
      "total": 5,
      "pass_rate": 0.80,
      "details": [
        {"text": "输出包含名称", "passed": true}
      ]
    },
    "B": {
      "passed": 3,
      "total": 5,
      "pass_rate": 0.60,
      "details": [
        {"text": "输出包含名称", "passed": true}
      ]
    }
  }
}
```

---

## analysis.json

事后分析器的输出。位于 `<grading-dir>/analysis.json`。

```json
{
  "comparison_summary": {
    "winner": "A",
    "winner_skill": "path/to/winner/skill",
    "loser_skill": "path/to/loser/skill",
    "comparator_reasoning": "比较器为什么选择获胜者的简短摘要"
  },
  "winner_strengths": [
    "处理多页文档的清晰分步指令",
    "包含捕获格式错误的验证脚本"
  ],
  "loser_weaknesses": [
    "模糊的指令'适当地处理文档'导致了不一致的行为",
    "没有验证脚本，代理不得不即兴发挥"
  ],
  "instruction_following": {
    "winner": {
      "score": 9,
      "issues": ["次要：跳过了可选的日志记录步骤"]
    },
    "loser": {
      "score": 6,
      "issues": [
        "没有使用技能的格式模板",
        "发明了自己的方法而不是遵循步骤 3"
      ]
    }
  },
  "improvement_suggestions": [
    {
      "priority": "high",
      "category": "instructions",
      "suggestion": "用明确的步骤替换'适当地处理文档'",
      "expected_impact": "将消除导致不一致行为的歧义"
    }
  ],
  "transcript_insights": {
    "winner_execution_pattern": "读取技能 -> 遵循 5 步流程 -> 使用验证脚本",
    "loser_execution_pattern": "读取技能 -> 方法不清楚 -> 尝试 3 种不同方法"
  }
}
```
