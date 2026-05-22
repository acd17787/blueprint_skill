# blueprint-skill

## Project Blueprint

`.blueprint.yaml` is the authoritative architecture and design-intent map for this project.

AI agents must:
1. Read `.blueprint.yaml` before making structural changes.
2. Keep implementation aligned with the blueprint's strategy, logic, interfaces, risks, and tradeoffs.
3. When a human edits the blueprint, compare the change against code and update implementation when requested.
4. When an agent changes architecture, modules, interfaces, or dependencies, update `.blueprint.yaml` in the same work.
5. If the user's request conflicts with the blueprint, call out the mismatch before proceeding.

The visual editor is `blueprint-editor.html`.
