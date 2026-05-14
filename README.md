# Skills For People getting ahead with Claude

## Install

### Claude Code

In the chat window:

1. Add the marketplace:

   ```
   /plugin marketplace add sspaynter/MattPocock-skills
   ```

2. Install the plugin:

   ```
   /plugin install MattPocock-skills
   ```

3. Reload:

   ```
   /reload-plugins
   ```

### Claude CoWork

1. Open **Customize**.
2. Under **Personal plugins**, click the **+**.
3. Choose **Create Plugin → Add Marketplace**.
4. Paste this URL:

   ```
   https://github.com/sspaynter/MattPocock-skills.git
   ```

5. Make sure the plugin is **enabled**.

After install, skills are namespaced under `MattPocock-skills:` — e.g. `/MattPocock-skills:grill-me`, `/MattPocock-skills:handoff`.

## Why These Skills Exist

I built these skills as a way to fix common failure modes I see with Claude Code, and other coding agents.

## Reference

### Productivity

General workflow tools, not code-specific.

- [**caveman**](./skills/productivity/caveman/SKILL.md) — Ultra-compressed communication mode. Cuts token usage \~75% by dropping filler while keeping full technical accuracy.
- [**grill-me**](./skills/productivity/grill-me/SKILL.md) — Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
- [**handoff**](./skills/productivity/handoff/SKILL.md) — Compact the current conversation into a handoff document so another agent can continue the work.
- [**write-a-skill**](./skills/productivity/write-a-skill/SKILL.md) — Create new skills with proper structure, progressive disclosure, and bundled resources.
