# Blueprint Editor

Create `blueprint-editor.html` as a single-file local editor for `.blueprint.yaml`. Prefer copying the canonical template from `assets/blueprint-editor.html`; only edit it when the user explicitly requests a UI change or the schema requires a new display surface.

## Required Behavior

- Match the canonical template's information architecture: top toolbar, `架构蓝图` / `文件归类` / `问题方案` tabs, segmented `树状` / `放射` / `全貌` layout controls, and a single `更多` menu for low-frequency actions.
- Load `./.blueprint.yaml` with `fetch` when the page is served over HTTP.
- Provide a file picker fallback for local `file://` usage.
- Parse and emit YAML with `js-yaml`.
- Render the component tree with D3 v7.
- Support tree layout and radial layout.
- Support dragging nodes in the radial graph without cursor offset jumps.
- Support search by `id`, `name`, `summary`, `type`, and dimension text.
- Select nodes by click and show an edit panel.
- Put `一句话说明` at the top of the selected-node panel and do not duplicate it with a separate `概要` block.
- Translate standard dimension keys for non-technical users: `strategy` as `为什么这样设计`, `logic` as `它怎么工作`, `interface` as `怎么和外界连接`, `config` as `可调设置`, `tradeoffs` as `取舍`, and `risks` as `风险`.
- Edit component `name`, `type`, `summary`, `code_path`, `depends_on`, and all `dimensions`.
- Add and delete dimension keys.
- Export the updated YAML as `.blueprint.yaml`.
- Show parse/load errors visibly in the page.

## UI Guidance

- Build an actual tool as the first screen: graph, toolbar, search, and edit panel.
- Keep controls compact and durable: toolbar buttons, segmented layout switch, file input, search input, export button.
- Hide diagnostics, file picker, YAML export, and manual reload behind `更多`; do not expose duplicate "more" menus.
- Keep visual language consistent with the canonical template. Do not introduce a separate branded header, gradient hero, floating zoom buttons, emoji-heavy controls, or a slide-out-only edit panel unless explicitly requested.
- Include file classification and problem-solution pages even when the YAML currently has no entries; show a short empty-state message.

## Knowledge / PM Mode Behavior

When the loaded YAML has `project_kind: knowledge`, the editor adapts to a project-management-oriented interface:

- Show `status` (状态/进度) as a color-coded `<select>` dropdown with four options: `未开始`, `进行中`, `已完成`, `阻塞`. The dropdown appears between the type field and the depends_on field. Each option has a corresponding color badge in the generated summary.
- Show `objective` (目标) as the first dimension in the dims section, labeled `目标`.
- Hide `code_path` from the form entirely.
- Rename the `depends_on` label to `前置依赖`.
- Hide `interface` and `config` dimensions from the dims section.
- Remap dimension labels: `strategy` as `策略`, `logic` as `执行方案`, `tradeoffs` as `权衡`, `risks` as `风险`.
- `plainExplain()` mentions objective and status (rendered as an inline HTML color badge) instead of strategy and logic.

For `project_kind: code` or `project_kind: hybrid`, the editor behaves exactly as before. Switching between modes is reactive: loading a different YAML file re-evaluates `project_kind` and redraws the panel.
- Use type color coding consistently. Suggested defaults:
  - `module`: blue
  - `class`: red
  - `function`: green
  - `pipeline`: orange
  - `config`: purple
  - fallback: gray
- Keep the graph usable with pan and zoom.
- Avoid nested cards and decorative backgrounds. Prioritize scanning and repeated editing.

## Implementation Notes

- CDN dependencies are acceptable for `d3@7` and `js-yaml`.
- Keep all HTML, CSS, and JavaScript in the single HTML file unless the user asks for a framework app.
- Start from `assets/blueprint-editor.html` to avoid style drift between IDEs and agents.
- Build a normalized in-memory tree from `components`; keep object references so edits update the backing YAML.
- When exporting, preserve top-level fields and component ordering.
- If automatic saving to disk is not available, use browser download and explain that limitation briefly.

## Verification

- Do not use `node --check blueprint-editor.html`; Node cannot check HTML files directly.
- Prefer opening the editor in a browser when browser automation is available.
- If a browser is not available, extract inline script blocks and run them through a JavaScript parser or `node` `vm.Script` check.
- Confirm the editor has a fallback file picker because `fetch('./.blueprint.yaml')` usually fails under `file://`.
- If browser automation blocks `file://` or local HTTP URLs such as `localhost`/`127.0.0.1`, report the browser-policy blockage clearly and use non-browser validation only as a partial fallback. Do not work around the browser policy through lower-level browser control.
