# Webb

> Starter template for an AI-powered website creation and maintenance assistant.

## What's Inside

| File/Folder | Purpose |
|-----------|-----------|
| `AGENTS.md` | Instructions for AI agents: skills, stack, rules |
| `DESIGN.md` | Design system: tokens, components, rules |
| `MARKETING.md` | Marketing config: brand voice, ICP, channels |
| `.agents/scripts/` | CLI scripts: WordPress and WooCommerce REST API |
| `ssg/` | Astro SSG/SSR frontend |
| `.env.example` | Environment variables: WP, AI API, analytics, deploy |

## Competencies

- **Design** — UI/UX, design system (Design as Code), typography, components
- **Marketing** — XEO (SEO+AEO+GEO), content strategy, analytics, Marketing as Code
- **Development** — WordPress, Astro JS, React JS, Infrastructure as Code, deploy

## Skills

| Skill | Folder | Purpose |
|-------|-------|-----------|
| Project Setup | `.agents/skills/ai-webmaster-project-setup/` | Adapt template for new project |
| Web Design | `.agents/skills/web-design/` | UI/UX, design system, components, layout |
| XEO Marketing | `.agents/skills/xeo-marketing/` | SEO + AEO + GEO — all search engines |
| Content Marketing | `.agents/skills/content-marketing/` | Strategy, content plan, briefs |
| Content WordPress | `.agents/skills/content-wordpress/` | Blog: posts, pages, media, WP REST API |
| Content WooCommerce | `.agents/skills/content-woocommerce/` | Catalog: products, variations, orders |
| Humanizer | `.agents/skills/humanizer/` | AI-trace removal, natural tone |

## Recommended Skills

Optional skills from the [skills.sh](https://skills.sh) ecosystem — install as needed to simplify common tasks and enhance the AI assistant.

| Skill | Repository | Purpose |
|-------|-------------|-----------|
| **Impeccable** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Design language for AI: 23 commands, 7 domain references (typography, color, motion, space, interaction, responsive, UX copy), anti-pattern detector. Mature layer on top of frontend design. |
| **Frontend Design** | [anthropics/skills](https://github.com/anthropics/skills) — `frontend-design` | Production frontend design: bold aesthetics, unique typography, animations, spatial composition. Deliberately avoids "AI patterns" (Inter, purple gradients). |
| **Canvas Design** | [anthropics/skills](https://github.com/anthropics/skills) — `canvas-design` | Museum-quality visual artifacts through philosophical aesthetic movements. PDF/PNG with minimal text — posters, covers, art objects. |
| **Web Design Guidelines** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — `web-design-guidelines` | UI code audit using Vercel's Web Interface Guidelines: design, accessibility, UX practices. Output in `file:line` format. |
| **Skill Creator** | [anthropics/skills](https://github.com/anthropics/skills) — `skill-creator` | Create and iteratively improve AI skills with structured evaluations and benchmarking. For packaging repeatable workflows into skills. |

Install example:
```bash
npx skills add https://github.com/anthropics/skills --skill frontend-design
```

## How to Use

1. Copy the template to a new project
2. Adapt `MARKETING.md` to your specific product
3. Configure `DESIGN.md` for your brand
4. Add project-specific skills to `.agents/skills/`
5. Connect to an AI assistant (Copilot, Claude Code, OpenCode) as a project

## AI Code Driven

AI Webmaster is built on the "everything as code" paradigm — three pillars, each transforming creative chaos into versioned, reproducible artifacts:

### Design as Code

Design decisions → JSON tokens → Style Dictionary → CSS/Swift/Kotlin. Design tokens are a single source of truth between designers and developers, eliminating manual handoff. Three token layers: option (raw palette) → decision (semantic) → component (contextual). Aliases (`{path.to.token}`) allow changing the product's visual language by modifying a few semantic tokens. W3C DTCG is developing an official format specification.

Context and instructions in `DESIGN.md`

> [Design as Code — design tokens and architecture](https://ddpa.ru/kb/ai/design/design-as-code/)

### Marketing as Code

Marketing operations are described as code: goals, constraints, and data, while AI systems autonomously generate, test, and optimize campaigns. The key shift: from fixed if-then rules to autonomous loops where AI operates on millions of dynamic segments. Humans set strategy and guardrails, AI executes.

Context and instructions in `MARKETING.md`

> [Marketing as Code — AI marketing automation](https://wpcraft.ru/kb/marketing/marketing-as-code/)

### Infrastructure as Code

Servers, databases, networks, and load balancers are described in configuration files and deployed automatically. Declarative, idempotent, reproducible: dev = staging = prod, all code in Git. For WordPress: infrastructure for a site is created with a single command.

Used:
- GitHub Actions for CI/CD,
- Docker for cloud infrastructure,
- AstroJS for design prototyping.
- `@wordpress/env` for local WordPress development.

> [Infrastructure as Code for WordPress](https://wpcraft.ru/kb/components/hosting/iac-wordpress/)



## Structure

```
ai-webmaster/
├── AGENTS.md                  # AI agents: skills, stack, rules
├── DESIGN.md                  # Design system
├── MARKETING.md               # Marketing config
├── .env.example               # Environment variables
├── README.md                  # This file
├── .agents/
│   ├── scripts/
│   │   ├── wp_api.mjs         # WordPress REST API (CLI)
│   │   ├── woo_api.mjs        # WooCommerce REST API (CLI)
│   │   └── functions.mjs      # Shared utilities
│   └── skills/
│       ├── ai-webmaster-project-setup/  # Starter skill
│       ├── web-design/                  # Design & layout
│       ├── xeo-marketing/               # SEO + AEO + GEO
│       ├── content-marketing/           # Content strategy
│       ├── content-wordpress/           # WordPress blog
│       ├── content-woocommerce/         # WooCommerce catalog
│       └── humanizer/                   # AI-trace removal
├── ssg/                       # Astro SSG/SSR frontend
│   ├── src/
│   │   ├── layouts/
│   │   └── pages/
│   └── astro.config.mjs
```

## License

MIT
