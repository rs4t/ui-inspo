---
name: ui-inspo
description: Curated UI inspiration and quick-rules list. UI component libraries, animation libraries, inspiration sites, small tools, "who sets the bar" reference products, and four short checklists (UX laws and animation principles, AI-slop indicators, unslop quick pass, beautiful animations). Use when starting or reviewing UI work and you need ready-made components, something to study, or a fast sanity check.
---

# UI inspo knowledge

Lookup lists, not a design process. When this skill is invoked, follow the steps below in order. Do not answer from memory.

## Steps

1. **Read every file in `references/` in full**, start to finish. Do not skim, do not stop at the table you think you need. Read each library and site name together with its URL and its description.
2. **Match the task to entries.** Pick the 2 to 4 closest libraries, sites or reference products by their descriptions. Say which you picked and why, in one line each.
3. **Look at each picked site, quietly.** Use the "Silent access" column in `resources.md`: the site's own MCP first, then the shadcn MCP, then `llms.txt` or `/r/registry.json`, then a plain page fetch. If the plain fetch is empty or blocked (JavaScript-only pages, 403), use a headless browser or scraper tool, never a visible window. Use a browser only when the faster options do not give the component list, install command and licence. If a site is down or blocked, say so and drop it. Do not describe a site you did not look at.
4. **Use what you saw**, not the one-line description. Check the licence and the install command before copying code.
5. **Run the relevant checklist** before finishing: `ai-slop-indicators.md` and `unslop-quick-pass.md` for any UI you produced, `animation-checklist.md` and `ux-laws.md` when motion or interaction is involved.

## Files

| Need | File |
|---|---|
| Ready-made components, animation libs, icons, generators | `references/resources.md` |
| Which product or studio to study for a category | `references/inspiration.md` |
| UX laws and the 12 animation principles | `references/ux-laws.md` |
| Flag AI-looking UI (20 indicators) | `references/ai-slop-indicators.md` |
| Fast cleanup order for an AI-made design (20 steps) | `references/unslop-quick-pass.md` |
| 20 animation rules with numbers | `references/animation-checklist.md` |

Use one component library per project. Borrow decisions from reference products, never their brand, copy or exact layout.
