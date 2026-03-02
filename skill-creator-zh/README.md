# Skill Creator - 中文版

这是 Anthropic skill-creator 技能的完整中文翻译版本。

## 关于此翻译

- **原始版本**：`../skill-creator/`
- **翻译日期**：2026-03-01
- **翻译内容**：所有 Markdown 文档已翻译成中文
- **保留内容**：Python 脚本、HTML 文件和其他代码文件保持原样

## 文件结构

```
skill-creator-zh/
├── SKILL.md                    # 主技能文件（中文）
├── LICENSE.txt                 # 许可证（原文）
├── README.md                   # 本文件
├── agents/                     # 代理说明（中文）
│   ├── analyzer.md
│   ├── comparator.md
│   └── grader.md
├── assets/                     # 资源文件（原文）
│   └── eval_review.html
├── eval-viewer/                # 评估查看器（原文）
│   ├── generate_review.py
│   └── viewer.html
├── references/                 # 参考文档（中文）
│   └── schemas.md
└── scripts/                    # Python 脚本（原文）
    ├── __init__.py
    ├── aggregate_benchmark.py
    ├── generate_report.py
    ├── improve_description.py
    ├── package_skill.py
    ├── quick_validate.py
    ├── run_eval.py
    ├── run_loop.py
    └── utils.py
```

## 已翻译文档

### 主文档
- ✅ **SKILL.md** - 技能创建器主文档，包含完整的使用说明

### 代理文档
- ✅ **agents/grader.md** - 评分代理说明
- ✅ **agents/comparator.md** - 盲比较代理说明
- ✅ **agents/analyzer.md** - 事后分析代理说明

### 参考文档
- ✅ **references/schemas.md** - JSON 模式定义

## 使用方法

此中文版技能的使用方法与原版完全相同。请参阅 `SKILL.md` 了解详细的使用说明。

## 注意事项

1. 所有 Python 脚本和 HTML 文件保持原样，因为它们是代码，不需要翻译
2. JSON 示例中的字段名保持英文，因为这些是程序接口
3. 代码块和命令行示例保持原样
4. 技术术语在首次出现时提供了中文解释

## 许可证

与原版相同，请参阅 `LICENSE.txt` 文件。
