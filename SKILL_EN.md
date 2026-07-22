---
name: annotate-code
description: >
  Automatically adds comments to functions and classes in your project, and analyzes/documents call relationships.
  Only triggers when the user explicitly mentions: "add comments", "annotate function/class", "comment code", "generate code documentation", "document call relationships", "analyze code dependencies/call chains", "write function comments", "annotate entire project".
---

# Code Annotator

## Overview

Two things:

1. **Annotate code**: Add standard-compliant comments to functions/classes/methods, following the project's existing style and language
2. **Document relationships**: Analyze call relationships, output Markdown + JSON docs to `annotate-code/` folder

---

## 1. Determine Scope

Extract three pieces of information from the user's request:

| Dimension | Meaning | Default |
|-----------|---------|---------|
| **Targets** | Which functions/classes/files | Must be specified by user; ask if unclear |
| **Scope** | Specific targets or full project | Only specified targets |
| **Call relations?** | Generate docs or just add comments | Generate call relationship docs |

### Target Identification

- **User specified names** → Grep for definitions, confirm after finding
- **User specified files** → Read file, extract all top-level functions/classes
- **User said "entire project"/"all code"** → Full project mode
- **Nothing is clear** → Ask, don't guess

### Duplicate Function Names

If a function name exists in multiple files, list all matches for the user to choose:
> "`handleError` is defined in 3 files: `src/utils.ts`, `src/api.ts`, `src/cli.ts`. Process all or pick one?"

If the user provides a full path or filename prefix (e.g., `src/utils.ts`'s `handleError`), no confirmation needed — process directly.

### Full Project Mode

When the user explicitly says "entire project":

1. Use Glob to count source files, inform the user of the scale
2. Over 50 source files → suggest batching, 10-15 per batch, prioritizing core modules
3. Skip `node_modules/`, `vendor/`, `dist/`, `build/`, `.git/`, test files (unless user requests)
4. Skip already-well-commented items and count them in the final report
5. Report progress after each batch

---

## 2. Execution Pipeline

```
Detect language → Scan code → Analyze calls → Generate comments → Write to source → Output docs
```

### 2.1 Detect Language & Comment Style

Determine language from file extensions and syntax. Then check existing comment style:

- **Existing comments present** → Follow the format (JSDoc/docstring/Javadoc etc.) and language (Chinese/English)
- **No comments** → Use the language's standard doc format + Chinese comments

See `references/comment-templates.md` for language-specific formats.

### 2.2 Scan Code

Use Grep + Read to locate target function definitions and body:

- Function name → `grep "def funcname\|function funcname\|func funcname"` etc.
- Class name → `grep "class ClassName"`
- File name → Read directly, regex-extract all function/class definitions

Read and understand the logic before writing any comments.

### 2.3 Analyze Call Relationships

For each target, analyze three dimensions:

**Direct relationships (required):**
- **callers**: Who calls this (within the project)
- **callees**: What it calls (project-internal functions)
- **peers**: Related functions in the same file/module

**Call chains (one level of indirection by default):**
- A→B→C, document the full chain in B's record
- Don't trace into external libraries/stdlib (mark as `[external]`)
- Highlight cross-file calls with file paths

**Class relationships:**
- Inheritance (extends), implementation (implements)
- Composition (holding instances)
- Implementors of interfaces/abstract classes

Mark uncertain calls (reflection, dynamic imports, etc.) as `[inferred]`.

### 2.4 Generate Comment Content

Good comments explain "what" and "why", not restate code. Cover for each target:

- **Summary** (required): One sentence + details if needed
- **Parameters** (required if any): Type + meaning + constraints
- **Returns** (required if any): Type + meaning
- **Side effects** (when applicable): I/O, state changes, DB operations
- **Notes**: Edge cases, known pitfalls, thread safety

### 2.5 Write to Source Files

Use Edit tool, place comments directly above the definition. Rules:

- Preserve existing indentation and blank line style
- Already well-commented → skip; incomplete → supplement missing parts
- **Only add comments — never change code logic, variable names, or formatting**

After completion, report concisely:
> Annotated N targets: `funcA()`, `funcB()`, `ClassC`. Docs in `annotate-code/`.
> Skipped M (reasons: already well-commented / definition not found / ...).

### 2.6 Generate Documentation

Create `annotate-code/` folder in the project root:

```
annotate-code/
├── README.md           # Index: annotated targets table + call relationship overview
├── relations.json      # Structured data (machine-readable)
├── functions/          # Per-file detailed documentation
└── call-graph.md       # Mermaid call graph
```

If `annotate-code/` already exists, update only the generated documentation files above. Preserve unrelated user files in that directory and mention any overwritten generated files in the final report.

See `references/output-format.md` for content format and field specifications.

---

## 3. Special Cases

### Existing Comments
- Complete (has description + params + returns) → skip
- Incomplete → supplement, preserving original content
- Outdated/wrong → replace, inform the user

### Large/Complex Functions
- Add step-by-step comments organized by logical sections
- Use longer explanations in `functions/*.md`

### Anonymous/Arrow Functions/Callbacks
- Exported-level (`export const foo = () => {}`) → annotate as normal
- Inline callbacks → don't annotate unless user-specified
- React/Vue/Svelte components → treat as functions, annotate Props and render logic

### Interfaces/Type Definitions
- Annotate each field's meaning
- Mark required/optional fields and constraints
- Record which classes implement this interface

### Full Project Mode
Follow the strategy in section 2. Report progress after each batch.

---

## 4. Bottom Lines

- **Only add comments, never touch code logic**
- **Variable names, function names, formatting — all untouched**
- If Edit can't match the exact insertion point, skip and inform the user
- After completion, report: how many processed, how many skipped, and why
- Use absolute paths or clickable relative paths for documentation locations
