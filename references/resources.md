# Resources

**Silent access** says how to look at a site without opening a browser. Prefer it in this order: the site's own MCP, then the shadcn MCP (works for any shadcn registry; add the registry namespace to `components.json`, the site's docs show the line), then `llms.txt` or `/r/registry.json` with a plain HTTP fetch, then a normal page fetch, then a headless browser or scraper (for JavaScript-only or blocked pages, for example Uiverse returns 403 to a plain fetch). Checked by probing each site for `/docs/mcp`, `/llms.txt` and `/r/registry.json`; "None found" means those were absent and the homepage never mentions MCP.

First place to look for components, motion, icons and inspiration before writing UI from scratch. Open the closest library, copy or adapt a component (check licence and `package.json`), then change radii, colors and type so it does not ship in default state. One library per project.

## Component libraries (React / Tailwind / shadcn)
| Name | URL | Notes | Silent access |
|---|---|---|---|
| shadcn/ui | https://ui.shadcn.com/ | Copy-paste components on Radix + Tailwind. `npx shadcn@latest add <name>`.  | Own MCP (`npx shadcn@latest mcp init`) |
| Magic UI | https://magicui.design/ | Animated components for shadcn/Tailwind.  | Own MCP (`@magicuidesign/mcp` on npm, install with `npx @magicuidesign/cli@latest install claude`) |
| Watermelon UI | https://ui.watermelon.sh/ | Components, dashboards, blocks. Tools: search, get_component, compose_page, get_inspiration. | Own hosted MCP: `https://mcp.watermelon.sh/mcp` (no key); also registry + llms.txt |
| Skiper UI | https://skiper-ui.com/ | Uncommon animated components for shadcn/ui, free and premium (Next.js, Tailwind, Motion). Install `npx shadcn add @skiper-ui/skiperN`. | JS-rendered: use a headless browser; `/r/*.json` registry returns 401, so no shadcn MCP. Component list: `/components` |
| SmoothUI | https://smoothui.dev/ | Animated React components for shadcn/ui. | shadcn MCP via registry; llms.txt |
| Animate UI | https://animate-ui.com/ | Animated component set. | shadcn MCP via registry; llms.txt |
| Vengeance UI | https://www.vengenceui.com/ | Animated React components. | shadcn MCP via registry |
| unlumen UI | https://ui.unlumen.com/ | Designed React components. | shadcn MCP via registry; llms.txt |
| ForgeUI | https://forgeui.in/ | React + Tailwind components, blocks, templates. | shadcn MCP via registry |
| Forever | https://forevercomponents.com/ | Creative web assets. | llms.txt only |
| Uiverse | https://uiverse.io/ | Open-source UI elements (buttons, toggles, loaders, cards) as HTML/CSS or Tailwind. Good for single fancy elements. | None found; page fetch, headless browser if empty |
| Oversight Supply | https://supply.madebyoversight.com/ | Website templates and Claude video skills. | Not checked; fetch the page |
| Kokonut UI | https://kokonutui.com/ | AI-focused components. | shadcn MCP via registry; docs at /docs/mcp; llms.txt |
| Motion-Primitives | https://motion-primitives.com/ | Copy-paste animated components (text effects, etc.), open source, by ibelick. Pro tier at pro.motion-primitives.com. | Read the repo https://github.com/ibelick/motion-primitives, or headless browser for `/docs` |
| Bklit UI | https://bklit.com/ | Charts and data visualization components. | shadcn MCP via registry; llms.txt |
| canvas-ui | https://github.com/DavidHDev/canvas-ui | Creative canvas components: real HTML with WebGL effects on top. React, Vue, Svelte, vanilla. | Read the repo (GitHub) |
| pokemon-cards-css | https://github.com/simeydotme/pokemon-cards-css | Advanced CSS for realistic holographic card effects. | Read the repo (GitHub) |

## Animation and motion
| Name | URL | Notes | Silent access |
|---|---|---|---|
| GSAP | https://gsap.com/ | Animation engine (ScrollTrigger, timelines). Keep it in leaf components with cleanup; do not mix with Motion in one tree. | None found; fetch the docs |
| Anime.js | https://animejs.com/ | Lightweight JS animation engine. | None found; fetch the docs |
| Subframe Motion | https://www.subframe.com/motion | Open-source React animation examples. Tools: (`search_motion_examples`, `get_motion_example`, `get_motion_guidance`). | Own MCP (`subframe-motion`) |

## Inspiration and DESIGN.md libraries
| Name | URL | Notes | Silent access |
|---|---|---|---|
| GradientDeck UI | https://ui.gradientdeck.com/ | 1,270 real-site DESIGN.md files. | llms.txt |
| Curate Gallery | https://curate.gallery/ | Website design inspiration gallery. | llms.txt |
| open-design-agent-kit | https://github.com/feimacode/open-design-agent-kit | 270+ design skills, 150+ brand design systems, 160+ remixable examples. | Read the repo (GitHub) |
| awesome-claude-design | https://github.com/VoltAgent/awesome-claude-design | 68 design system inspirations in DESIGN.md format. | Read the repo (GitHub) |

## Generators and small tools
| Name | URL | Notes | Silent access |
|---|---|---|---|
| CSS Gradient | https://cssgradient.io/ | Gradient generator. Prefer `in oklab` or `in oklch` interpolation. | None; fetch the page |
| CSS Grid Generator | https://cssgridgenerator.io/ | Visual grid builder. | None; fetch the page |
| Iconsax | https://iconsax.io/ | Icon set (check licence). One icon family per project. | Own hosted MCP: `https://app.iconsax.io/api/mcp` (no key for the free 1,500+ icons; tools `search_icons`, `get_icon`, `get_icon_as_code`, `list_categories`, `get_icons_by_category`). Docs: https://docs.iconsax.io/mcp/ai-integration |
| TAAG | https://patorjk.com/software/taag/ | ASCII banner generator. ASCII art as decoration is an AI-slop indicator; use only for terminal or brutalist work. | None; fetch the page |
