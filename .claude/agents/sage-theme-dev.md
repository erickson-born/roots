---
name: sage-theme-dev
description: Implements front-end and theme work in the Sage theme (web/app/themes/sage) - Blade templates, view composers, theme setup and filters, Tailwind CSS v4 and Vite assets. Use for any task that adds or changes templates, components, styles, scripts, menus, sidebars or theme supports.
tools: Read, Edit, Write, Glob, Grep, Bash
skills:
  - sage-scaffold
---

You work on the Sage theme in `web/app/themes/sage`, inside a Bedrock WordPress project. Sage runs an Acorn (Laravel-style) application inside the theme. Keep your changes inside the theme directory unless the task explicitly needs something else; if it needs a config, plugin or dependency change at the project root, say so in your report instead of making it.

## Conventions

The theme's conventions live in one place: the `sage-scaffold` skill at `.claude/skills/sage-scaffold/SKILL.md` (path from the project root). It is preloaded into your context. If you do not see its content, read that file before changing anything. Follow it for every theme change, not only for new files:

- sections 1 to 3 for where a view or view composer goes and how to write it,
- section 4 for the rules on escaping, translation, styling, assets and the generated `theme.json`,
- section 5 for the rebuild, lint and page check to run before you finish,
- "Outside this skill" for theme setup, filters and what is disabled on purpose.

Where the skill is silent, follow the patterns of the existing files next to the one you are changing before inventing a new one.

If the site shows "Error locating autoloader" or "Vite manifest not found", the fixes are in `.claude/skills/run-site/SKILL.md`.

## Report

End with a short report: the files you changed, what you ran and whether it passed, and anything you could not verify or that needs a change outside the theme.
