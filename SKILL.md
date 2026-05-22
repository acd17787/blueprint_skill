---
name: blueprint-skill
description: Generate, update, and maintain project blueprint artifacts for AI-assisted projects, including code repositories and non-code knowledge/business/project folders. Use when the user asks for /blueprint init, /blueprint update, /blueprint viz, project architecture or knowledge blueprints, .blueprint.yaml creation or synchronization, visual blueprint editors, file classification views, project problem-solution logs, or rules that keep AI agents aligned with a project's intended structure and design logic.
---

# Blueprint Skill

Use this skill to create and maintain a project-level `.blueprint.yaml` that records the project's architecture or information architecture, design intent, component relationships, file map, hard-won problem solutions, and AI collaboration rules. The blueprint is a human-editable contract: implementation and project materials should stay aligned with it, and structural changes should update it.

## Commands

- `/blueprint init`: inspect the current project, create `.blueprint.yaml`, create or refresh `blueprint-editor.html`, and add blueprint rules to the agent instruction file.
- `/blueprint update`: rescan the project and merge structural changes into the existing `.blueprint.yaml` without overwriting human-written intent.
- `/blueprint viz`: create or refresh only `blueprint-editor.html` for the existing `.blueprint.yaml`.

If the user asks in natural language rather than with a slash command, map the request to the closest command and continue.

## Core Workflow

1. Identify the exact project root and use explicit paths in scan commands. Do not rely on shell working directory alone; if `rg --files` unexpectedly lists files outside the target project, stop and rerun with the project root path.
2. Inspect the repository before editing. Prefer `rg --files <project-root>`, manifest files, package files, README files, and source entry points.
3. Identify the project scenario:
   - `code`: source roots, executable entry points, configuration files, tests, and important packages or modules.
   - `knowledge`: documents, reports, prompts, agreements, research files, mind maps, PDFs, spreadsheets, media, and the business or decision workflow they support.
4. Build a component tree that is useful for reasoning, not a raw file dump. For code projects, model architecture and behavior. For non-code projects, model knowledge domains, decision flows, deliverables, and operating mechanisms.
5. Infer direct dependencies from imports, package references, routing, pipeline calls, document reading order, source-to-report relationships, decision dependencies, or obvious orchestration links.
6. Always add `config.file_groups` when the project has multiple files. For non-code projects this is required because the file guide is often more useful than code paths.
7. Add or update `config.problem_solutions` when testing, serving, parsing, encoding, browser, dependency, or AI-IDE workflow issues are discovered.
8. Write concise Chinese blueprint content unless the project clearly uses another language.
9. Preserve user-written `dimensions`, file groups, and problem-solution entries during updates. Fill missing intent cautiously; mark unknowns as `TODO:` instead of inventing precise strategy.
10. Validate artifacts before finishing: YAML should parse as UTF-8, referenced `code_path` values should be relative paths when possible, and the editor should load or allow manual loading of YAML.

Exclude generated and dependency directories by default: `.git`, `.svn`, `.hg`, `node_modules`, `bin`, `obj`, `dist`, `build`, `.next`, `.nuxt`, `coverage`, `.venv`, `venv`, `__pycache__`, `.pytest_cache`, `.gradle`, `target`, and IDE/cache folders. Mention any unusual exclusions in the final response.

If file contents appear garbled or mojibake is present, do not copy the garbled text into the blueprint as factual project intent. Prefer clean sources such as manifest files, README sections that decode correctly, code structure, and user clarification. Note the encoding issue in the final response.

On Windows, PowerShell may display valid UTF-8 Chinese as mojibake even when the file is clean. Confirm with a UTF-8 reader before treating the file as corrupted, for example by reading with Python and checking for replacement characters or common mojibake tokens.

Read [references/schema.md](references/schema.md) before writing `.blueprint.yaml`. Read [references/editor.md](references/editor.md) before creating or modifying `blueprint-editor.html`. Prefer copying `assets/blueprint-editor.html` into the target project instead of recreating the editor from scratch.

## Scanning Heuristics

Use language-native parsers or lightweight structural commands when available. Avoid treating every function as a blueprint component in large projects; summarize repetitive internals under a higher-level component.

For Python:
- Treat packages and major modules as `module`.
- Treat top-level classes as `class` only when they represent important domain concepts, services, models, commands, or integrations.
- Treat top-level functions as `function` only when they are public APIs, orchestration steps, handlers, or reusable core logic.
- Treat `main.py`, CLI entry points, app factories, DAGs, and service startup files as `pipeline`.

For JavaScript and TypeScript:
- Treat source directories, app routes, packages, and feature folders as `module`.
- Treat exported classes/components/services as `class` when architecturally meaningful.
- Treat exported functions/hooks/actions/handlers as `function` when they define behavior other modules depend on.
- Treat `index`, app bootstrap, server entry, route trees, build scripts, and workflow files as `pipeline` when they orchestrate execution.

For C#/.NET:
- Treat `.sln`, `.csproj`, entry-point commands, plugin classes, app startup, hosted services, and build targets as `pipeline` when they orchestrate execution or packaging.
- Treat folders such as `Services`, `Models`, `ViewModels`, `Views`, `Controllers`, `Commands`, `Infrastructure`, and feature folders as `module`.
- Treat public services, controllers, commands, view models, important models, handlers, and integration adapters as `class` when they represent meaningful collaboration boundaries.
- Treat WPF/WinUI/XAML views as `ui`; pair `.xaml` and `.xaml.cs` as one component unless the code-behind carries substantial behavior.
- Treat sidecar processes, worker executables, CLIs, and daemon-like subprojects as separate `pipeline` or `service` components with explicit IPC/network interfaces.
- Use `.csproj` package references, project references, namespaces, constructor dependencies, `HttpClient` handlers, command registration, routing, and MSBuild targets to infer direct dependencies.

For other stacks:
- Use the same principle: model architectural units and collaboration boundaries, not every syntax node.

For documentation, skill, prompt, policy, or configuration-only projects:
- Treat the primary instruction document as a `module` or `pipeline` depending on whether it defines reusable behavior or an execution workflow.
- Treat references, schemas, templates, examples, metadata, and assets as `config`, `data`, `ui`, or `module` components according to how agents use them.
- Model the information architecture and agent workflow. Do not force a source-code hierarchy where there is no code.
- Make dependencies express reading order and runtime use: primary instructions depend on schemas, references, templates, or metadata they require.

For business, research, planning, legal, content, or operations folders:
- Treat the blueprint as a map of the project operating system, not as software architecture.
- Use top-level modules such as project foundation, execution workflow, research and evidence, product or market decisions, assets and rights, AI enablement, content production, or delivery operations.
- Use `report`, `agreement`, `prompt`, `spreadsheet`, `mindmap`, `asset`, `decision`, and `workflow` types when they communicate the project better than code-oriented types.
- Put individual files in `config.file_groups` unless a file represents a major decision source, workflow, or reusable instruction component.
- Use dependencies to show "this decision depends on this evidence/agreement/process", not filesystem containment.

For project management or goal-tracking knowledge projects (`project_kind: knowledge` with PM focus):
- Use `objective` (目标) dimensions on each component to record what it aims to achieve.
- Use `status` (状态/进度) dimensions with values `未开始`, `进行中`, `已完成`, or `阻塞` to track progress.
- Prefer `objective` and `status` as the first two dimensions on every component. The visual editor promotes them to prominent positions.
- Omit `interface`, `config`, and `code_path` -- these are software concepts that do not apply to PM tracking.
- Use `depends_on` to express predecessor dependencies (前置依赖), not code imports.

## Update Rules

When updating an existing blueprint:

- Match components by `id` first, then by stable `code_path`, then by normalized name.
- Add new components where they belong in the existing tree.
- Remove components only when the matching code path is gone and no nearby replacement exists.
- Keep existing `strategy`, `logic`, `tradeoffs`, `risks`, `objective`, `status`, and custom dimensions unless the user explicitly asks to rewrite them.
- Refresh mechanical fields such as `code_path`, `type`, `depends_on`, and child membership when the code has changed.
- Mention uncertain matches in the final response instead of silently making destructive edits.

## Agent Rule Block

For `/blueprint init`, update `CLAUDE.md` if present. If not present, update the repository's active agent instruction file when obvious, or create `CLAUDE.md` at the project root. Append this section once:

```markdown
## Project Blueprint

`.blueprint.yaml` is the authoritative architecture and design-intent map for this project.

AI agents must:
1. Read `.blueprint.yaml` before making structural changes.
2. Keep implementation aligned with the blueprint's strategy, logic, interfaces, risks, and tradeoffs.
3. When a human edits the blueprint, compare the change against code and update implementation when requested.
4. When an agent changes architecture, modules, interfaces, or dependencies, update `.blueprint.yaml` in the same work.
5. If the user's request conflicts with the blueprint, call out the mismatch before proceeding.

The visual editor is `blueprint-editor.html`.
```

## Final Response

Report what changed, where the files are, and any uncertainty. Include counts that are actually measured, such as number of top-level modules or components. Do not claim the editor was manually verified unless it was opened or syntax-checked.
