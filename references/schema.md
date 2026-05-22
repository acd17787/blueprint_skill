# Blueprint Schema

Use this schema for `.blueprint.yaml`.

```yaml
version: "1.0"
name: "Project name"
description: "One-sentence project description"
project_kind: code # code | knowledge | hybrid

components:
  - id: stable-kebab-id
    name: "Human readable name"
    type: module
    summary: "Short node label"
    dimensions:
      strategy: "Why this component exists and why it is shaped this way"
      logic: "How it works at the algorithm, flow, or orchestration level"
      interface: "Inputs, outputs, public contracts, or events"
      config:
        key: value
      tradeoffs: "Accepted compromises and alternatives"
      risks: "Known limitations, fragile assumptions, or operational risks"
    depends_on:
      - other-component-id
    code_path: src/example/file.py
    children: []

config:
  key: value
```

## Required Fields

- `version`: string, currently `"1.0"`.
- `name`: project name inferred from package metadata, README, repository folder, or user input.
- `description`: short project description.
- `project_kind`: `code`, `knowledge`, or `hybrid`. Use `knowledge` for non-code folders made of documents, research, prompts, contracts, assets, or operational plans.
- `components`: list of architectural components.

## Component Fields

- `id`: stable lowercase kebab-case identifier. Prefer meaningful IDs over file hashes.
- `name`: concise human-readable name.
- `type`: one of `module`, `class`, `function`, `pipeline`, `config`, `service`, `data`, `ui`, `test`, or another clear local type when needed. For non-code projects, local types such as `report`, `agreement`, `prompt`, `spreadsheet`, `mindmap`, `asset`, `decision`, and `workflow` are encouraged when clearer.
- `summary`: one sentence, optimized for graph display.
- `dimensions`: open map of explanatory views. Preserve custom keys.
- `depends_on`: direct component IDs only. Do not include transitive dependencies.
- `code_path`: project-relative path when the component maps to code.
- `children`: nested components. Omit or use `[]` when there are no children.

## Dimension Guidance

Prefer these standard dimensions:

- `strategy`: design intent, selection rationale, and role in the architecture.
- `logic`: execution flow, algorithms, data movement, state transitions, or orchestration.
- `interface`: inputs, outputs, events, route contracts, public APIs, schemas, or side effects.
- `config`: key parameters, environment variables, feature flags, or defaults.
- `tradeoffs`: known compromises and why they are acceptable.
- `risks`: fragility, scaling limits, unclear ownership, or operational hazards.

Use `TODO:` for unknown intent. Do not fabricate certainty from code shape alone.

For `project_kind: knowledge` (project management focus):

- `objective`: 核心目标或预期成果。PM 模式下替代 `strategy` 作为首要说明项。
- `status`: 当前进度状态，取值为 `未开始`、`进行中`、`已完成`、`阻塞` 之一。编辑器会渲染为彩色下拉选择器和徽章。
- `strategy`: 策略或执行思路。
- `logic`: 执行方案或操作流程。
- `tradeoffs`: 已知权衡。
- `risks`: 风险。

PM 模式下编辑器自动隐藏 `interface` 和 `config` 维度，将 `depends_on` 标签改为"前置依赖"，并隐藏 `code_path` 字段。

## Shape Rules

- Keep top-level components to the main architectural areas of the project.
- Keep a component's direct children around 5 to 9 items when possible. If there are many siblings, group them by feature, layer, or responsibility.
- Use dependencies to explain collaboration between components, not every import edge.
- Keep YAML deterministic: stable ordering, stable IDs, no generated timestamps unless requested.
- Do not model generated blueprint artifacts such as `.blueprint.yaml`, `blueprint-editor.html`, or appended agent rule blocks as core components unless the project is specifically about those artifacts. Prefer listing generated files under top-level `config.artifact_files`.

## File Classification

Use top-level `config.file_groups` when the user needs a project file guide. Keep this separate from `components`: components explain architecture and intent; file groups help humans find files.

For `project_kind: knowledge`, `config.file_groups` is expected whenever the folder has more than a few files. The file guide should answer "which document should I open for this task?" rather than mirror the directory tree.

```yaml
config:
  file_groups:
    - id: app-runtime
      name: "Application runtime"
      summary: "Files that run the main product."
      files:
        - path: src/app.js
          role: "Main browser-side logic."
        - path: src/server.js
          role: "Local development server."
```

Prefer 5 to 10 file groups. Group code projects by user purpose: entry points, UI, services/API, data/storage, browser extension, deployment, documentation, generated assets, and tests. Group knowledge projects by decision source, research reports, prompts/workflows, legal/commercial documents, exports, generated artifacts, and AI-facing instructions.

## Problem Solution Log

Use top-level `config.problem_solutions` to preserve hard-won debugging knowledge for AI IDEs. This is not a changelog. It should capture repeatable traps, symptoms, failed attempts, the working solution, and where to look next time.

```yaml
config:
  problem_solutions:
    - id: local-editor-server
      problem: "The browser shows ERR_CONNECTION_REFUSED for the blueprint editor."
      symptoms:
        - "127.0.0.1 refuses connection."
      root_cause: "No local server is listening, or the browser cannot see that loopback service."
      solution: "Start serve-blueprint-editor.js and use the LAN IP if 127.0.0.1 is isolated."
      avoid:
        - "Do not keep refreshing without checking the port listener."
      files:
        - serve-blueprint-editor.js
```

Prefer short, operational entries. Include:

- `problem`: what went wrong in human terms.
- `symptoms`: visible errors, logs, or user-facing behavior.
- `root_cause`: the actual cause once known.
- `solution`: the working fix or workflow.
- `avoid`: failed approaches or things that caused regressions.
- `files`: relevant files or commands.
