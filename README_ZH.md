# annotate-code-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![English Docs](https://img.shields.io/badge/Docs-English-blue.svg)](README.md)

一个 Claude Code 技能，为项目中的函数和类自动添加规范的结构化注释，并生成包含 Mermaid 调用图的调用关系文档。

## 为什么需要？

阅读没有注释的代码很痛苦。你在文件之间跳来跳去追踪"谁调用了谁"，每个函数都得通读一遍才能理解。这个技能自动化了这些工作：通读代码、写好注释、生成一份文档文件夹作为项目的代码地图。

## 功能

| 功能 | 说明 |
|------|------|
| **智能注释** | 添加 docstring/JSDoc/Javadoc 注释，跟随项目已有风格 |
| **调用关系分析** | 追踪调用者、被调用者，生成跨文件调用链 |
| **结构化输出** | 生成 `annotate-code/` 文件夹：README + JSON + Mermaid 图 |
| **多语言支持** | Python、TypeScript、JavaScript、Java、Go、Rust、C/C++、Kotlin、Swift |
| **范围可控** | 指定函数/文件，或整个项目 |

## 快速开始

在 Claude Code 中安装：

```bash
# 从 Releases 下载 .skill 文件后：
claude skills install annotate-code.skill
```

或者克隆后手动链接：

```bash
git clone https://github.com/lhao17202-hue/annotate-code-skill.git
cp -r annotate-code-skill ~/.claude/skills/annotate-code/
```

## 使用示例

### 给指定函数加注释

```
> 帮我在 src/auth.ts 里给 login 和 createSession 加注释，分析调用关系

已为 2 个目标添加注释：login()、createSession()。
文档在 annotate-code/ 下。
```

### 给整个文件加注释

```
> 帮我把 src/models.py 这个文件里的所有函数和类都加上注释

已为 9 个目标添加注释：User、UserRepository 及其 7 个方法。
文档在 annotate-code/ 下。
```

### 给整个项目加注释

```
> 帮我把整个项目的代码都加上注释，记录所有调用关系

已为 27 个目标添加注释。
跳过 5 个（已有完整注释：3 个，未找到定义：2 个）。
文档在 annotate-code/ 下。
```

## 输出结构

```
annotate-code/
├── README.md           # 总览：已注释列表 + 调用关系概览
├── relations.json      # 结构化数据（机器可读）
├── functions/          # 按源文件分模块的详细说明
│   ├── auth.md
│   └── models.md
└── call-graph.md       # Mermaid 调用关系图
```

### relations.json 示例

```json
{
  "meta": {
    "project_language": "python",
    "scope": ["login"],
    "total_targets": 1
  },
  "targets": [{
    "name": "login",
    "file": "src/auth.py",
    "callers": [{"name": "AuthController.authenticate", "file": "src/controllers/auth.py"}],
    "callees": [{"name": "verifyPassword", "file": "src/auth.py"}],
    "call_chains": [
      "AuthController.authenticate → login() → verifyPassword() → [外部] bcrypt.compare"
    ]
  }]
}
```

### Mermaid 调用图示例

```mermaid
graph TD
    A[AuthController.authenticate] --> B[login]
    B --> C[verifyPassword]
    B --> D[createSession]
    C --> E[(bcrypt.compare<br/>外部)]
    D --> F[(jwt.sign<br/>外部)]
```

## 支持的语言

| 语言 | 注释格式 |
|------|---------|
| TypeScript / JavaScript | JSDoc |
| Python | Google-style Docstring |
| Java | Javadoc |
| Go | Godoc |
| Rust | Rustdoc |
| C / C++ | Doxygen |
| Kotlin | KDoc |
| Swift | Swift Doc |

完整模板见 [references/comment-templates.md](references/comment-templates.md)。

## 技能文件

| 文件 | 说明 |
|------|------|
| [SKILL.md](SKILL.md) | 技能定义（中文版） |
| [SKILL_EN.md](SKILL_EN.md) | 技能定义（英文版） |
| [references/comment-templates.md](references/comment-templates.md) | 9 种语言的注释格式模板 |
| [references/output-format.md](references/output-format.md) | 输出文档的格式规范 |
| [evals/evals.json](evals/evals.json) | 评估测试用例 |

## 评估结果

对包含 19+ 个未注释函数/类的 3 文件 Python 项目进行测试：

| 指标 | 使用技能 | 不使用技能 |
|------|---------|-----------|
| 注释质量 | 100% | 100% |
| 结构化输出（README + JSON + Mermaid） | **100%** | 0% |
| 跨文件调用追踪 | **100%** | 33% |

技能确保每次都能生成一致性、结构化、可机器读取的文档。

## 参与贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

MIT — 见 [LICENSE](LICENSE)。
