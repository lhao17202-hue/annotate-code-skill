# annotate-code-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![中文文档](https://img.shields.io/badge/文档-中文-red.svg)](README_ZH.md)

A Claude Code skill that automatically adds structured comments to functions and classes in your project, and generates call relationship documentation with Mermaid graphs.

## Why?

Reading uncommented code is painful. You jump between files trying to trace "who calls what", and every function you encounter requires reading the entire body to understand its purpose. This skill automates that work: it reads the code once, writes proper comments, and produces a documentation folder that serves as a map of your project.

## What It Does

| Feature | Description |
|---------|-------------|
| **Smart Annotation** | Adds docstring/JSDoc/Javadoc comments following your project's existing style |
| **Call Relationship Analysis** | Traces callers, callees, and call chains across files |
| **Structured Output** | Generates `annotate-code/` folder with README + JSON + Mermaid graphs |
| **Multi-language** | Supports Python, TypeScript, JavaScript, Java, Go, Rust, C/C++, Kotlin, Swift |
| **Scope Control** | Annotate specific functions/files or the entire project |

## Quick Start

Install the skill in Claude Code:

```bash
# Download the .skill file from releases, then:
claude skills install annotate-code.skill
```

Or clone and link manually:

```bash
git clone https://github.com/lhao17202-hue/annotate-code-skill.git
cp -r annotate-code-skill ~/.claude/skills/annotate-code/
```

## Usage Examples

### Annotate specific functions

```
> 帮我在 src/auth.ts 里给 login 和 createSession 加注释，分析调用关系

已为 2 个目标添加注释：login()、createSession()。
文档在 annotate-code/ 下。
```

### Annotate a whole file

```
> 帮我把 src/models.py 这个文件里的所有函数和类都加上注释

已为 9 个目标添加注释：User、UserRepository 及其 7 个方法。
文档在 annotate-code/ 下。
```

### Annotate the entire project

```
> 帮我把整个项目的代码都加上注释，记录所有调用关系

已为 27 个目标添加注释。
跳过 5 个（已有完整注释：3 个，未找到定义：2 个）。
文档在 annotate-code/ 下。
```

## Output Structure

```
annotate-code/
├── README.md           # Index with annotated targets table + call overview
├── relations.json      # Machine-readable structured data
├── functions/          # Per-file detailed documentation
│   ├── auth.md
│   └── models.md
└── call-graph.md       # Mermaid call graph diagrams
```

### Sample relations.json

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
      "AuthController.authenticate → login() → verifyPassword() → [external] bcrypt.compare"
    ]
  }]
}
```

### Sample Mermaid Call Graph

```mermaid
graph TD
    A[AuthController.authenticate] --> B[login]
    B --> C[verifyPassword]
    B --> D[createSession]
    C --> E[(bcrypt.compare<br/>external)]
    D --> F[(jwt.sign<br/>external)]
```

## Supported Languages

| Language | Comment Format |
|----------|---------------|
| TypeScript / JavaScript | JSDoc |
| Python | Google-style Docstring |
| Java | Javadoc |
| Go | Godoc |
| Rust | Rustdoc |
| C / C++ | Doxygen |
| Kotlin | KDoc |
| Swift | Swift Doc |

See [references/comment-templates.md](references/comment-templates.md) for full templates.

## Skill Files

| File | Description |
|------|-------------|
| [SKILL.md](SKILL.md) | Skill definition (Chinese) |
| [SKILL_EN.md](SKILL_EN.md) | Skill definition (English) |
| [references/comment-templates.md](references/comment-templates.md) | Comment format templates for 9 languages |
| [references/output-format.md](references/output-format.md) | Output documentation format specification |
| [evals/evals.json](evals/evals.json) | Evaluation test cases |

## Evaluation Results

Tested against a 3-file Python project with 19+ uncommented functions/classes:

| Metric | With Skill | Without Skill |
|--------|-----------|---------------|
| Comment Quality | 100% | 100% |
| Structured Output (README + JSON + Mermaid) | **100%** | 0% |
| Cross-file Call Tracking | **100%** | 33% |

The skill ensures consistent, structured, machine-readable documentation every time.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
