# Skills For People getting ahead with Claude

## Quickstart (30-second setup)

1. **Install**

   Add this marketplace branch to Claude Code or Claude CoWork:

   ```
   /plugin marketplace add sspaynter/MattPocock-skills#ss42/to-share
   ```

   Then install the plugin:

   ```
   /plugin install MattPocock-skills
   ```

2. **Reload** — in the chat window, type:

   ```
   /reload-plugins
   ```

3. **Done** — skills are namespaced under `MattPocock-skills:` (e.g. `/MattPocock-skills:grill-me`, `/MattPocock-skills:handoff`).

## Why These Skills Exist

I built these skills as a way to fix common failure modes I see with Claude Code, and other coding agents.

## Reference

### Productivity

General workflow tools, not code-specific.

- [**caveman**](./skills/productivity/caveman/SKILL.md) — Ultra-compressed communication mode. Cuts token usage \~75% by dropping filler while keeping full technical accuracy.
- [**grill-me**](./skills/productivity/grill-me/SKILL.md) — Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
- [**handoff**](./skills/productivity/handoff/SKILL.md) — Compact the current conversation into a handoff document so another agent can continue the work.
- [**write-a-skill**](./skills/productivity/write-a-skill/SKILL.md) — Create new skills with proper structure, progressive disclosure, and bundled resources.

### 