---
name: fallback-coding-styleguide
description: >-
  Default TypeScript, JavaScript, and React coding styleguide for when the
  repository has no project-scoped coding or React styleguide skill. Load only
  when writing or editing code in repos without local styleguide skills. Never
  load for code reviews or conversation-only turns.
---

# Fallback Coding Styleguide

1. **Local skills win.** If a project-scoped skill covers the area (such as a local `coding-styleguide`, `jsx-styleguide`, or `code-guide`), use it and skip this skill.
2. **Read the relevant reference before writing or editing code:**
   - [references/code-guide.md](references/code-guide.md) — formatting, whitespace, types, functions, naming, imports, comments, enums.
   - [references/react-guide.md](references/react-guide.md) — React/JSX, component order, event handlers, error wrappers, conditional rendering, state (Zustand/MobX).
3. **Keep it current.** When the user corrects a style choice or states a lasting preference, propose the exact edit. Skip one-offs; keep these files lean.
