# Divi5 Toolkit

A Claude Code plugin for Divi 5 development. It looks up selectors, generates and validates Divi-ready CSS, scaffolds page sections, and audits project CSS. It checks responsive layouts, accessibility, and Core Web Vitals, diagnoses symptoms, and learns from errors. Its Divi 5 knowledge base tracks every Divi release and is field-verified against live Divi markup.

**Current with Divi 5.21.0** (December 2026):
- **New in 5.21:** container query and `svh` / `lvh` / `dvh` units in sizing fields, Accordions that start closed, a shared CSS cache, and a Button hover rule that custom padding now has to beat.
- **Design system:** Components + Slots, Variable Groups & Modes (native light/dark theming), Variable Math (`calc()`/`clamp()` in builder fields), Gradient Variables, Variable Generators.
- **Tools:** Icon Manager, Variable Fonts, CSS Grid Editor, Loop Filters, Aspect Ratio / Framing, pseudo-class editing, Composable Settings, Canvas system, Loop Builder.
- **Modules added since 5.6:** Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed, Tooltip, Post Filter, Charts, Gravity Forms, Imagely Gallery, Payment Button, Slot.

## Why This Exists

Divi's own AI tools act on builder content. That includes the AI Agents (5.12+) inside the Visual Builder, the official Divi MCP from Elegant Themes, and the [third-party Divi MCP servers](#divi-site-mcp-servers-third-party-optional).

This plugin gives Claude deep Divi 5 knowledge where the rest of your work happens: your CSS files, child theme, terminal, editor, and CI/CD pipeline. It knows Divi's selectors, specificity rules, breakpoints, Design Variables and how they render on the frontend, Free-Form CSS, Composable Settings, Components, the Canvas system, and the full module library. You don't have to provide that context by hand. Its builder-first rule also tells you when a Divi setting makes custom CSS unnecessary.

## Features

- **One-Command Setup**: `/divi5-toolkit:setup` detects your installed Divi version, child theme, and CSS prefix and writes the project config for you
- **Selector Lookup**: `/divi5-toolkit:selector blurb title` returns the wrapper, inner selectors, a paste-ready override, and the Free-Form CSS equivalent in seconds
- **CSS Generation**: Divi 5-ready CSS in four formats (Theme Options, Code Module, Child Theme, Free-Form CSS)
- **Section Scaffolding**: Complete page section templates (hero, pricing, FAQ, etc.) with CSS, responsive design, and accessibility baked in
- **Compatibility Validation**: Checks button specificity, numbered selectors, `!important` usage, CSS variable scope, format correctness, accessibility
- **Project Audit**: Whole-project CSS health scoring with graded report and prioritized fix list
- **Responsive Device Check**: Verifies a page at 9 real device sizes (360px Android through 2560px ultrawide) — live viewport testing + screenshots via a browser MCP server, or static CSS risk analysis without one
- **Accessibility Checking**: WCAG 2.1 AA compliance — focus indicators, color contrast, reduced motion, touch targets
- **Divi 5 Knowledge Base**: Complete selector reference, 20+ D5-native modules, Components + Slots, Design Variables (including Modes and Math) and their frontend CSS output, Preset hierarchy, responsive breakpoints, Composable Settings, Canvas system, Loop Builder + Loop Filters, and the per-version bug-fix history from 5.2 to 5.21
- **Error Learning**: Paste Divi errors — the plugin analyzes, fixes, and remembers the pattern
- **Self-Updating**: `/divi5-toolkit:research` refreshes the plugin's own knowledge base from upstream Divi sources on demand (recommended weekly — check `last_research` in your config)
- **Migration Support**: Converts Divi 4 CSS patterns for Divi 5 compatibility
- **CSS Examples**: Animation patterns, dark mode (including a Divi 5.20 Variable Modes bridge), WooCommerce, accessibility fixes, design tokens, button variants, forms, Loop Builder, new-module styling

## Quickstart

Already have the plugin loaded? (See [Installation](#installation) if not.)

From your project root, in Claude Code:

```
/divi5-toolkit:setup
```

It reads `wp-content/themes/Divi/style.css` for the installed version, finds your child theme and existing CSS class prefix, asks at most three questions, and writes `.claude/divi5-toolkit.local.md`. (Manual alternative: copy `plugins/divi5-toolkit/templates/divi5-toolkit.local.md` to that path and edit `css_prefix`.)

Type `/divi5-toolkit:` — autocomplete should show all 10 commands. Try one:

```
/divi5-toolkit:generate primary button with gold hover state
```

You should get back Divi 5-ready CSS with `body` prefix, `!important`, your custom prefix, and paste instructions. That's it — you're up and running.

**Next steps:**
- [`docs/workflows.md`](docs/workflows.md) — Build a full landing page, migrate from Divi 4, audit a project, add dark mode, etc.
- [`docs/usage.md`](docs/usage.md) — What every command, agent, and skill does in detail
- [`docs/configuration.md`](docs/configuration.md) — Tune the plugin for your project type

## Commands

| Command | Description |
|---------|-------------|
| `/divi5-toolkit:setup` | Create or refresh the project config — auto-detects Divi version, child theme, CSS prefix |
| `/divi5-toolkit:selector` | Look up the right selector for any module/sub-element, with override + Free-Form patterns |
| `/divi5-toolkit:generate` | Generate Divi 5-ready CSS for any component |
| `/divi5-toolkit:validate` | Validate CSS for Divi 5 compatibility |
| `/divi5-toolkit:convert` | Convert existing CSS to Divi 5 format |
| `/divi5-toolkit:diagnose` | Diagnose a Divi 5 symptom/error and return root cause + fix |
| `/divi5-toolkit:research` | Research latest Divi 5 updates |
| `/divi5-toolkit:scaffold` | Generate complete page section templates |
| `/divi5-toolkit:audit` | Run a full project CSS audit with scoring |
| `/divi5-toolkit:responsive` | Check a page across device sizes (phones, tablets, laptops, widescreen) — live browser testing via MCP, or static CSS analysis |

## Agents

| Agent | Triggers When |
|-------|---------------|
| `divi5-validator` | After writing/editing CSS files (via PostToolUse hook, if `auto_validate: true`) |
| `divi5-error-learner` | When you paste Divi error messages or describe CSS issues |
| `divi5-researcher` | On-demand via `/divi5-toolkit:research` or when unknown Divi errors need research |
| `divi5-accessibility` | When reviewing CSS for accessibility, or when writing interactive element styles |
| `divi5-performance` | When the user mentions performance, Core Web Vitals (LCP, INP, CLS), slow Divi pages, render-blocking CSS, font loading, or cache-plugin conflicts |

## Skills

| Skill | Activates When |
|-------|----------------|
| `divi5-css-patterns` | Writing CSS for Divi, styling Divi modules |
| `divi5-compatibility` | Validating CSS, troubleshooting Divi issues |
| `divi5-performance` | Optimizing Divi performance, working with Critical CSS / Dynamic CSS / Inline Stylesheets, debugging LCP/INP/CLS, configuring local fonts and image preloading |

## Documentation

The tables above are quick references. For depth, see the `docs/` directory:

| Doc | What's Inside |
|---|---|
| [**`docs/usage.md`**](docs/usage.md) | Detailed reference: every command (purpose, args, example, output), every agent (triggers, behavior, output), every skill (when it activates, what it provides), every CSS example, every hook |
| [**`docs/configuration.md`**](docs/configuration.md) | Every config setting explained, with rationale and recommended values for solo dev, agency, government, WooCommerce, prototype, and legacy project types |
| [**`docs/workflows.md`**](docs/workflows.md) | Step-by-step guides: first-time setup, build a landing page, migrate from Divi 4, audit an inherited project, add dark mode, build a WooCommerce grid, off-canvas menu, accessibility compliance, debug "styles not applying", refresh knowledge base, check a page across device sizes |
| [**`docs/troubleshooting.md`**](docs/troubleshooting.md) | FAQ + diagnostic steps for plugin issues, Divi CSS issues, builder issues, plugin conflicts, migration issues, performance, and accessibility |

Internal docs:
- [`CLAUDE.md`](CLAUDE.md) — Developer guidance for working ON the plugin (architecture, conventions, contributing)
- [`STATE.md`](STATE.md) — Project state snapshot (current version, component inventory, knowledge topics)

## What the Plugin Knows

### Divi 5 Architecture
- React 18-based, no Shadow DOM — standard DOM with `et_pb_*` classes
- JSON block storage (no shortcodes)
- Dynamic CSS (94% smaller stylesheets)
- Critical CSS (eliminates render-blocking requests)
- Composable Settings (5.2) — toggle any design option on any sub-element
- Components + Slots (5.15) — global modules became Components; instances render with no wrapper class, and filled Slots render `.et_pb_global_slot`
- Design Variables emitted as `:root` custom properties (`--gcid-*`, `--gvid-*`); Variable Modes switch them through `data-divi-mode-*` attributes and `@scope`

### CSS Integration Methods
1. Theme Options (global, no tags)
2. Page-Level CSS
3. **Free-Form CSS** with `selector` keyword (new in D5)
4. Module Element fields (properties only)
5. Code Module (with `<style>` tags)
6. **Custom HTML Wrappers** (new in D5)
7. **Semantic Elements** (new in D5)
8. Child Theme
9. **Attributes Panel** (replaces old CSS ID & Classes)

### Module Library
- 40+ built-in modules with complete selector reference
- 20+ D5-native modules: Group, Carousel Group, Before/After Image, Canvas Portal, Dropdown, Icon List, Link, Lottie, Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed (5.6), Tooltip (5.8), Post Filter + Post Filter Item (5.10), Charts, Gravity Forms, Imagely Gallery, Payment Button (5.11), Slot (5.15, inside Components)
- Contact Form 7 Styler (5.3)
- 17+ WooCommerce product modules

### Canvas System (New in D5)
- **Main Canvas** — primary page content
- **Local Canvases** — per-page detached workspaces
- **Global Canvases** — site-wide reusable canvases
- **Canvas Portal Module** — inject canvas content at specific locations
- **Interaction Builder** — cross-canvas interactions (Click, Mouse, Viewport, Load triggers)
- Off-canvas menus, popups, mega menus, staging areas

### Design System
- 7 Design Variable types (Colors, Fonts, Numbers, Images, Text, Links, Gradients)
- Variable Generators: Sizing (5.4), Relative Colorscheme (5.4), Color Scale + Harmony (5.6)
- 4-tier Preset hierarchy (Option Group, Element, Stacked, Nested)
- Composable Settings — enable any option on any sub-element
- Variable Fonts + advanced typography controls (5.9), visual CSS Grid Editor (5.9)
- Components + Slots (5.15) — global modules as Components with per-instance selective sync
- Icon Manager (5.17), Variable Math + nested variables in `calc()`/`clamp()` (5.18), Variable Groups & Modes with Toggle Mode interactions (5.20)
- CSS custom properties fully supported

### Responsive Design
- 7 breakpoints (3 active by default: Phone 767px, Tablet 980px, Desktop)
- 4 optional: Phone Wide 860px, Tablet Wide 1024px, Widescreen 1280px, Ultra Wide 2560px
- All breakpoint widths customizable

### Accessibility Support
- Semantic Elements (change div to nav, header, section, etc.)
- ARIA attributes via Attributes panel
- Focus indicator patterns (Divi removes defaults)
- Reduced motion support
- WCAG 2.1 AA color contrast guidance
- Touch target sizing

### Troubleshooting Knowledge
- Cache plugin conflicts (WP Rocket RUCSS, LiteSpeed, Autoptimize)
- Security plugin issues (Wordfence firewall)
- WooCommerce styling problems
- Divi 4 to 5 migration patterns
- Debugging with Safe Mode, DevTools, D5 Dev Tool
- Divi 5.2–5.21 bug fix history (transform corruption, box-shadow hover, loop CSS, linter false positives, cache-related style loss, preset-class override, migrated Free-Form CSS, the 5.15 Components conversion, 5.18 preset-ID omission, 5.20 stacked-preset priority, the 5.21 Button hover padding rule, and the per-version fixes documented in the compatibility skill)

### CSS Example Library
- **Button Variants** — primary, secondary, outline, sizes
- **Design Tokens** — complete design system template, plus how to alias Divi's own variables (`var(--gcid-primary-color)`)
- **Animations** — fade, slide, scale, stagger, hover effects with reduced-motion
- **Dark Mode** — system-aware with a manual toggle, plus a Divi 5.20+ bridge that drives native Variable Modes from `prefers-color-scheme` and remembers the visitor's choice
- **WooCommerce** — product grids, cards, cart, checkout
- **Accessibility** — focus indicators, skip links, screen reader utilities, high contrast
- **Responsive 7-Breakpoints** — full 2025-aligned breakpoint template
- **Loop Builder** — CSS Grid card layouts, masonry, product cards, horizontal lists, pagination
- **Forms** — Divi 5.3 pseudo-class editing (:checked/:focus/:active), custom checkboxes/radios, Contact Form 7 Styler
- **New Modules (5.6–5.11)** — Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed, Tooltip, Post Filter, Gravity Forms, Charts, Payment Button styling (Slot / Components selectors live in the selector reference)
- **Critical CSS** — hand-crafted above-the-fold template (in divi5-performance skill)
- **Font Loading** — local @font-face with CLS-prevention metric overrides (in divi5-performance skill)

## Optional MCP Servers

No MCP servers required. For extended capabilities, add to your `.mcp.json`:

### Context7 (Documentation Lookup)
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

### Playwright (Browser Testing)
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

### A11y (Accessibility Testing)
```json
{
  "mcpServers": {
    "a11y": {
      "command": "npx",
      "args": ["-y", "a11y-mcp"]
    }
  }
}
```

**Windows users:** Wrap in `"command": "cmd", "args": ["/c", "npx", "-y", "..."]`

### Divi site MCP servers (third-party, optional)

These servers connect an AI client to a live WordPress site so it can read and edit Divi 5 page content: module trees, presets, variables, Theme Builder. They complement this plugin; they don't replace it. They work on the builder content stored in WordPress, while Divi5 Toolkit works on your CSS files, child theme, and CI. Elegant Themes' own Divi MCP has shipped and is free (announced December 23, 2026; not field-verified here).

| Server | Focus | Model |
|---|---|---|
| **DiviFlash MCP** | Turns briefs, screenshots, or Figma links into draft pages. Runs locally for coding clients or over HTTPS for cloud AI apps. Requires DiviFlash 5.8.0+. | Included with DiviFlash plans |
| **MCP for Divi 5** (Divi Cake) | Dry-run previews, preset and variable updates, Theme Builder edits, versioned rollbacks | Paid |
| **DiviOps Agent** | Builds and edits native Divi 5 pages from briefs or Figma exports. Pro adds SEO workflows and cross-site transfers. | Freemium |
| **Novamira** | Divi 5 module trees, query loops, dynamic bindings, display conditions, Theme Builder / Library items | Divi 5 tools need Pro |
| **Wiplink** | WordPress.org connector that exposes Divi 5 design tokens and module schemas to Claude, ChatGPT, Codex, and CLI agents | Free |
| **Respira** | Cross-builder (Divi 4 and 5 among others) with snapshots / undo | Check vendor |

They write to your site, so point them at staging or take a backup first. Pricing and requirements change often; check each vendor's page. The plugin doesn't depend on, or test against, any of them.

## Configuration

Create `.claude/divi5-toolkit.local.md` in your project root. Full template at `plugins/divi5-toolkit/templates/divi5-toolkit.local.md`.

Key settings:

```yaml
validation_mode: advisory             # "advisory" (warnings) or "strict" (blocking errors)
default_format: theme-options         # "theme-options" | "code-module" | "child-theme" | "free-form"
auto_validate: true                   # validate CSS files automatically after Write/Edit
divi_version: "5.21"                  # target Divi version — set by /setup, read by most commands
css_prefix: my                        # your custom CSS class prefix
active_breakpoints:                   # which of Divi 5's 7 breakpoints to use
  - phone
  - tablet
  - desktop
accessibility_level: aa               # "aa" | "aaa" | "off" — strictness of accessibility checks
flag_composable_alternatives: true    # suggest builder-native alternatives to custom CSS (Divi 5.2+)
scaffold_style: light                 # "light" | "dark" | "brand" — default color scheme for /scaffold
last_research: 2026-12-20             # auto-updated by divi5-researcher
```

**What each setting affects:**

| Setting | Read by |
|---------|---------|
| `validation_mode` | `/validate`, `divi5-validator` |
| `default_format` | `/generate`, `/scaffold`, `/convert` |
| `auto_validate` | PostToolUse hook |
| `divi_version` | `/setup` (writes), `/selector`, `/generate`, `/audit`, `/diagnose`, `/responsive`, `divi5-performance` |
| `css_prefix` | `/setup` (writes), `/selector`, `/generate`, `/scaffold`, `/convert`, `/diagnose`, `/responsive` |
| `active_breakpoints` | `/generate`, `/scaffold`, `/responsive` |
| `accessibility_level` | `/validate`, `/audit`, `/diagnose`, `/responsive`, `divi5-accessibility` |
| `flag_composable_alternatives` | `/validate`, `/convert`, `/audit` |
| `scaffold_style` | `/scaffold` |
| `last_research` | `/research`, `divi5-researcher` |

## Installation

The quickest route is to install it from GitHub. Alternatively, load a local checkout per session or persistently (auto-loads in specific projects or globally).

### Option 0 — Install from GitHub (simplest)

```bash
claude plugin marketplace add cjsimon2/Divi5-ToolKit
claude plugin install divi5-toolkit@divi5-local
```

Inside Claude Code, the one-step form is `/plugin install divi5-toolkit --marketplace cjsimon2/Divi5-ToolKit`. To pick up new releases later, run `claude plugin marketplace update divi5-local` and then `claude plugin update divi5-toolkit@divi5-local`.

### Option 1 — Per-session (one-off, no setup)

From your project directory, start Claude Code with the `--plugin-dir` flag:

```bash
claude --plugin-dir "/path/to/Divi5-ToolKit/plugins/divi5-toolkit"
```

The plugin loads for that session only. Use this for testing or occasional use.

### Option 2 — Per-project (recommended for active Divi work)

Auto-load the plugin whenever you start Claude Code in a specific project. This uses Claude Code's local marketplace mechanism — no actual marketplace publication required.

In your website project root, create `.claude/settings.local.json` (gitignored — keeps your absolute path machine-local):

```json
{
  "extraKnownMarketplaces": {
    "divi5-local": {
      "source": {
        "source": "directory",
        "path": "/absolute/path/to/Divi5-ToolKit"
      }
    }
  },
  "enabledPlugins": {
    "divi5-toolkit@divi5-local": true
  }
}
```

Make sure `.claude/settings.local.json` is in your project's `.gitignore` so the absolute path doesn't get committed:

```
.claude/settings.local.json
.claude/*.local.json
```

Then start Claude Code from the project directory — `/divi5-toolkit:` should autocomplete.

### Option 3 — Global (always loaded everywhere)

Same JSON as Option 2, but write it to `~/.claude/settings.json` instead of the per-project file. The plugin will be available in every Claude Code session on your machine.

### How it works

The repo root is a marketplace. `.claude-plugin/marketplace.json` lists one plugin, whose own manifest lives at `plugins/divi5-toolkit/.claude-plugin/plugin.json`. Claude Code looks for `marketplace.json` at exactly that path inside any directory (or GitHub repo) you register as a marketplace.

The `extraKnownMarketplaces` entry in your settings tells Claude Code to treat the local directory as a marketplace; Claude reads `.claude-plugin/marketplace.json` from that directory to discover what plugins are available; `enabledPlugins` activates the plugin from that marketplace.

The marketplace name is `divi5-local` (declared inside `.claude-plugin/marketplace.json`). It must match the key you use in `extraKnownMarketplaces` and the part after the `@` in `enabledPlugins`. The reference patterns in the JSON above use that name verbatim — change them in lockstep if you want a different name.

No publication, validation, or CLI registration step is needed.

## Directory Structure

```
divi5-toolkit/                            # ← repo root + marketplace root
├── .claude-plugin/
│   └── marketplace.json                 # Marketplace manifest (lists plugins)
├── plugins/
│   └── divi5-toolkit/                   # ← plugin lives in a subdirectory
│       ├── .claude-plugin/
│       │   └── plugin.json              # Plugin manifest (name, version)
│       ├── commands/                     # Slash commands
│       │   ├── setup.md                 # NEW v2.5.0
│       │   ├── selector.md              # NEW v2.5.0
│       │   ├── generate.md
│       │   ├── validate.md
│       │   ├── convert.md
│       │   ├── diagnose.md              # NEW v2.2.0
│       │   ├── research.md
│       │   ├── scaffold.md
│       │   ├── audit.md
│       │   └── responsive.md             # NEW v2.3.0
│       ├── agents/                       # Autonomous agents
│       │   ├── divi5-validator.md
│       │   ├── divi5-error-learner.md
│       │   ├── divi5-researcher.md
│       │   ├── divi5-accessibility.md
│       │   └── divi5-performance.md     # NEW v2.2.0
│       ├── skills/                       # Auto-activating skills
│       │   ├── divi5-css-patterns/
│       │   │   ├── SKILL.md
│       │   │   ├── examples/
│       │   │   │   ├── button-variants.css
│       │   │   │   ├── design-tokens.css
│       │   │   │   ├── animations.css
│       │   │   │   ├── dark-mode.css
│       │   │   │   ├── woocommerce.css
│       │   │   │   ├── accessibility.css
│       │   │   │   ├── responsive-7-breakpoints.css
│       │   │   │   ├── loop-builder.css          # NEW v2.2.0
│       │   │   │   ├── forms.css                 # NEW v2.2.0
│       │   │   │   └── new-modules.css           # NEW v2.2.0
│       │   │   └── references/
│       │   │       ├── divi-selectors.md
│       │   │       └── responsive-breakpoints-2025.md
│       │   ├── divi5-compatibility/
│       │   │   ├── SKILL.md
│       │   │   └── references/
│       │   │       └── unit-conversions.md
│       │   └── divi5-performance/                # NEW v2.2.0
│       │       ├── SKILL.md
│       │       ├── examples/
│       │       │   ├── critical-css.css
│       │       │   └── font-loading.css
│       │       └── references/
│       │           └── core-web-vitals.md
│       ├── hooks/
│       │   ├── hooks.json               # Event handlers
│       │   └── css-validate.sh
│       ├── templates/
│       │   └── divi5-toolkit.local.md   # Configuration template
│       └── .mcp.json
├── docs/                                 # End-user documentation
│   ├── usage.md                         # Detailed component reference
│   ├── configuration.md                 # Config setting reference
│   ├── workflows.md                     # Step-by-step scenarios
│   └── troubleshooting.md               # FAQ + diagnostic steps
├── scripts/
│   └── lint.sh                          # Repo lint (frontmatter, JSON, docs coverage) — NEW v2.5.0
├── .github/workflows/validate.yml        # CI: lint + `claude plugin validate .` — NEW v2.5.0
├── CLAUDE.md                             # Developer guidance (working ON the plugin)
├── STATE.md                              # Project state snapshot
└── README.md
```

## Changelog

### v2.7.0 (December 24, 2026)

- **Knowledge base caught up to Divi 5.21.0** (December 22, 2026). The help-center changelog was read in full and checked against a live site that updated from 5.20.1 to 5.21.0:
  - **New in 5.21:** container query units in width settings and Global Number Variables; `svh` / `lvh` / `dvh` in sizing controls; Accordions can start closed; Contact Form success and error message styling; Gallery Slider arrow and dot colors; separate Logo Image controls in the Hero module; eligible posts share cached CSS. No new modules.
  - **Three new Common Issues in the compatibility skill**, each with symptom, cause and fix:
    - A Button changes width on hover after custom padding. 5.21 prints an `!important` `:hover` padding rule at specificity (1,0,0) for Buttons with icons switched off, so `body .et_pb_button:hover` no longer wins. The fix is `#page-container` in the selector plus `!important`; a separate `:hover` selector is not needed.
    - A search results page has none of the Theme Options Custom CSS. Divi builds that page's stylesheet without the custom CSS store (5.20.1 and 5.21.0). The fix is a few lines in a site plugin.
    - CSS on a disabled breakpoint stopped applying. Before 5.21 it applied by mistake.
  - A "Fixed in 5.21" history (12 items) in the compatibility skill, a 5.21 builder-first section in the css-patterns skill, 5.21 selector notes (the Menu inline centered logo classes, `.et_pb_text_legacy_alignment`, `.header-logo-container` inside `:where()`, `.et_password_protected_form`), and the 5.21 cache changes in the performance skill.
  - **Field-verified on a live 5.21.0 site (December 23 and 24):**
    - Where the custom CSS store is delivered: inline in `et-critical-inline-css` on a page or post, in `et-cache/taxonomy/category/<id>/et-divi-customizer-….min.css` on a category archive, in the page's own `et-cache/<id>/et-core-unified-….min.css` on a 404 page, and nowhere on search results.
    - A page's static CSS file can be left over from before a Custom CSS save. Requesting the page again does not rebuild it; re-saving the page does.
    - A four-column flex row switches at 862px, not at 980 or 767. Read the page's own media queries.
    - Text modules with a set font size and default line height now print `line-height:var(--et_global_body_font_height,1.7em)`; measured pages came out 1–2px shorter on phones.
    - The global heading and body `font-family` rules end in `,Helvetica,Arial,Lucida,sans-serif`, and self-hosted video URLs end in `#t=0.001`.
- **The official Divi MCP has shipped** (announced December 23, 2026): free, for WordPress 6.9+, enabled at Divi > Divi MCP. The README, the css-patterns skill, `/research` and the researcher agent now say so. It is not field-verified here. Still open: its minimum Divi version, and whether any tool can write the Custom CSS store.
- **Docs:** four new troubleshooting entries (Button width on hover after 5.21, search results without Custom CSS, CSS on a disabled breakpoint, one page keeping the old Custom CSS after a save). `/diagnose` routes the 5.21 version-gated bugs. `docs/configuration.md` adds the 5.21 row.
- **Config:** template default `divi_version` bumped `"5.20"` → `"5.21"`; `last_research` bumped to `2026-12-24`. All agents and commands reference 5.21 as current. No new commands, agents or skills; no breaking changes. The GitHub repository description now reads Divi 5.21.

### v2.6.0 (December 21, 2026)

- **Knowledge base caught up to Divi 5.20.1** (December 5, 2026) from 5.13.1 — 13 releases. Elegant Themes stopped publishing per-version release-notes posts after 5.15, so this refresh is built from the help-center changelog, the theme-releases feature posts, and the help-center reference articles:
  - **5.14 (September 28):** beta phases declared over; Show Labels on Email Optin + Comments; Post Slider swipe controls; Column Module Elements CSS now beats phone gutter/stacked-width rules; Theme Options CSS no longer loads in the builder's top window; sticky-state CSS on CPT pages. 97 fixes.
  - **5.15 (October 9):** **Components + Slots** — global modules auto-converted to Components (detached settings now inherit the component value instead of rendering empty), new **Slot** module, selective sync ("Make Editable on Instances"), nested components, Components Manager. 89 fixes; 5.15.1 on October 10.
  - **5.16 (October 16):** multi-select + bulk editing; Menu **Collapsible Mobile Menu**. **5.17 (October 22):** **Icon Manager** (custom SVG / icon-font collections), native icons as WOFF2.
  - **5.18 (October 27):** **Variable Math**, nested variables, variables inside `calc()`/`clamp()`/`min()`/`max()` in builder fields; presets stop emitting CSS IDs / `id` attributes (reverses 5.13). 5.18.1/5.18.2 fixed Theme Additional CSS skipping TB layout styles and SVG hover fill/stroke.
  - **5.19 (November 6):** Divi Notes (builder-only); MultiView/Waypoints scripts pruned. **5.19.1 (November 18):** **Static** positioning, deleted components stop rendering their instances, late global CSS variables FOUC fixed.
  - **5.20 (December 3):** **Variable Groups & Modes**; stacked Option Group Presets publish in authored priority order; global variables + Customizer typography cached; WP block styles dropped on Divi-only pages; no image download at breakpoints where the image is removed; layout-import CSS sanitization fix. **5.20.1 (December 5):** **Toggle / Add / Remove Mode** interaction actions (native light/dark switching).
  - css-patterns skill: 5.14–5.20 builder-first sections, Slot in the module table, Variable Math and Variable Modes subsections, preset-priority note. Compatibility skill: 9 new Composable Settings rows, 6 new Common Issues, "Fixed in 5.14" through "Fixed in 5.20" histories, 6 new error-reference rows (and the preset-ID row corrected), Components migration note. Performance skill: 5.14–5.20 frontend changes (block-styles dequeue snippet now counter-productive, WOFF2 icons, script pruning, caching). Selector reference: 5.14–5.20 notes (Components, Slot, preset-ID reversal). `dark-mode.css` and `design-tokens.css` headers point to Variable Modes and Variable Math first. `font-loading.css` icon section mentions the Icon Manager.
  - **Field-verified on a live 5.20.1 site with a temporary test page (since deleted):**
    - Component instances render with no wrapper, class or data attribute. Each instance gets its own order classes, and instances are stored as `divi/global-layout` blocks.
    - A filled Slot renders `.et_pb_global_slot` (a Group). An empty Slot renders nothing.
    - Variable Math compiles to native `clamp()`/`calc()` with `var(--gvid-…)`.
    - Variable Modes work through `data-divi-mode-<type>="vm-<id>"` attributes plus a `divi-variable-modes` stylesheet built on `@scope`. Toggle Mode interactions only flip the attribute and don't persist across reloads.
    - Custom SVG icons are CSS masks colored by `--divi-icon-svg-color` (default `currentColor`).
    - `dark-mode.css` gains a "Divi 5.20+ bridge" script for OS-preference detection and persistence.
    - Gotcha: adding the first mode creates a base mode that can't be deleted, and it keeps a ~2 KB mode stylesheet on every page.
    - Still open: official Divi MCP release status.
- **Field-verified on a live 5.20.1 site:** Divi emits global variables as `:root` custom properties that module CSS references with `var()`. Default global colors use readable names (`--gcid-primary-color`, `--gcid-body-color`, …), custom colors use random IDs (`--gcid-7lrtdb031h`), image variables use `--gvid-*`, global fonts use `--et_global_*`, and layout defaults use `--content-width` / `--row-gutter-*` / `--module-gutter`. The css-patterns skill now has a table of which ones are safe to alias, and `design-tokens.css` shows how. Also confirmed: the ETmodules icon font serves WOFF2 with `font-display: swap`, and Divi-only pages ship no WordPress block styles.
- **Research process:** `/research`, the researcher agent, and CLAUDE.md now use the help-center changelog (`help.elegantthemes.com/en/articles/9973580-divi-5-update-status`) as the source of truth, since `divi-5-<major>-<minor>-release-notes` URLs 404 from 5.16 on.
- **README rewritten** for 5.20: new intro and positioning (Divi's AI Agents and MCP servers edit builder content; this plugin works on files and CI), an install-from-GitHub option, a corrected "How it works" manifest layout, updated feature/knowledge/example lists, and official changelog links. The GitHub repository description now reads Divi 5.20.
- **Docs:** new "Divi site MCP servers" README section listing third-party Divi 5 MCP servers (DiviFlash MCP, MCP for Divi 5, DiviOps, Novamira, Wiplink, Respira) and the official Divi MCP's status. Eight new troubleshooting entries (Components conversion, preset-ID omission, preset priority change, Theme Options CSS in the builder, Variable Modes not switching colors, block styles on 5.20, mode toggle not persisting, leftover modes stylesheet). `/diagnose` routes the new version-gated bugs. `docs/configuration.md` adds 5.14–5.20 rows.
- **Knowledge:** new "Page content or layout disappeared" recovery entry in the compatibility skill, verified against Elegant Themes' Divi 5 recovery guide and Migrator docs. Divi 5 stores the layout in `post_content` as block markup, so WordPress Revisions can restore it; the builder History panel is session-only; Theme Builder layouts live in their own `et_*_layout` posts. `/diagnose` routes "content disappeared" symptoms to it; matching `docs/troubleshooting.md` entry added.
- **Config:** template default `divi_version` bumped `"5.13"` → `"5.20"`; `last_research` bumped to `2026-12-20`. All agents and commands reference 5.20 as current. No breaking changes.

### v2.5.0 (September 25, 2026)

- **New:** `/divi5-toolkit:setup` — creates (or refreshes) `.claude/divi5-toolkit.local.md` without copying the template by hand. Detects the installed Divi version from `wp-content/themes/Divi/style.css`, finds a child theme (`Template: Divi`) and defaults `default_format` to `child-theme` when present, infers the dominant custom CSS class prefix from existing stylesheets, notices WooCommerce and existing design tokens, and asks at most three questions. Refresh mode adds keys introduced by newer plugin versions while preserving every existing value (including `learned_errors` and `research_notes`).
- **New:** `/divi5-toolkit:selector` — instant selector lookup ("blurb title", "toggle open", "woo add to cart"). Returns the wrapper class, inner selectors, a paste-ready override scoped to your `css_prefix`, the Free-Form CSS equivalent, a builder-native alternative when one exists, the version the module shipped in, and a verify-in-DevTools caveat for 5.8+ modules. Offline by design. `/diagnose` and `/validate` now point to it when the root cause is targeting the wrong class.
- **Knowledge base caught up to Divi 5.13.1** (September 18, 2026) from 5.11:
  - **5.12 (September 4):** **AI Agents** (natural-language builder automation), Filters gained **backdrop blur / invert / sepia**, presets now emit CSS classes / interactions / wrapper attributes on the frontend and no longer override the module's own Attributes class, Contact Form field Border/Box Shadow/Filters apply to the field wrapper, host page caches no longer fully purged on every save, WooCommerce bulk-edit timeouts fixed, WordPress 7.1 block-editor compatibility. 71 fixes.
  - **5.13 (September 14):** expanded **LayoutStyle unit coverage** for display/gap/flex, **migrated Divi 4 Free-Form CSS now applies on the frontend**, Contact Form **Show Labels** option, Slider swipe-controls bar, Conditional Display-hidden modules no longer load JS/webfonts, Theme Builder header/footer background bleed fixed, preset custom IDs emitted, four security fixes. 65 fixes. **5.13.1 (September 18):** Divi AI model refresh.
  - Both core skills, the selector reference, and the performance skill document the above; the compatibility skill adds 5 Composable Settings rows, three new "Common Issues" entries (preset class override, migrated Free-Form CSS, TB background bleed), "Fixed in 5.12" / "Fixed in 5.13" histories, and three error-reference rows. The researcher agent and `/research` know the Elegant Themes release-notes URL pattern, use divichangelog.com for exact dates, and watch for the announced **Components + Slots** feature.
- **CI + lint:** new `scripts/lint.sh` (JSON parse, shell syntax + LF check, command/agent frontmatter ↔ filename, every command/agent documented in README + `docs/usage.md`, every template config key consumed by a component, `plugin.json` version ↔ README changelog ↔ STATE.md, every `${CLAUDE_PLUGIN_ROOT}` reference resolves) and `.github/workflows/validate.yml` running it plus `claude plugin validate .` on every push and PR.
- **Docs:** README positioning updated for Divi's 5.12 AI Agents (they run inside the builder; this plugin runs on your files and CI). Quickstart and First-Time Setup use `/setup`. Three new troubleshooting entries. `docs/configuration.md` adds 5.12 / 5.13 rows and the `/setup` / `/selector` consumers. Fixed a stale `marketplace.json` path in troubleshooting.
- **Config:** template default `divi_version` bumped `"5.11"` → `"5.13"`; `last_research` bumped to `2026-09-25`. All agents and commands reference 5.13 as current. No breaking changes.

### v2.4.0 (August 26, 2026)

- **Knowledge base caught up to Divi 5.11** (August 15, 2026) from Divi 5.6. Five minor Divi releases shipped on the new weekly cadence:
  - **5.7 (June 10):** Gradient picker overhaul, **Gradient Variables** (7th Design Variable type), gradient/image text fills, text-stroke. 72 fixes.
  - **5.8 (June 20):** Customizable **Workspaces**, **Tooltip module**. Fixed false CSS linter errors on nested selectors, cache-related style loss, LiteSpeed over-purging. 66 fixes.
  - **5.9 (July 13):** **Variable Fonts** + new typography controls (drop caps, text columns, hyphenation, text direction), visual **CSS Grid Editor** with start/end/span offsets. 65 fixes.
  - **5.10 (August 11):** **Post Filter + Post Filter Item modules** (front-end Loop Builder filtering with bookmarkable URL params), row-granular below-the-fold lazy loading, deferred local videos, corrected Visual Builder fluid breakpoint sizing. 85 fixes.
  - **5.11 (August 15):** **Charts, Gravity Forms, Imagely Gallery, Payment Button modules**; flexbox `alignItems` CSS classes on Column/Section/Row/Group. 18 fixes.
- **Both core skills refreshed:** `divi5-css-patterns` documents the 5.7–5.11 additions with builder-first guidance (Gradient Variables over repeated `linear-gradient()`, Grid Editor over `grid-template-*` CSS, builder typography over custom text CSS); `divi5-compatibility` extends the Composable Settings table with 9 new builder-native equivalents and the per-version bug fix history through 5.11.
- **`divi5-performance` skill** covers the 5.10 native lazy-loading/deferred-video pipeline and 5.9 variable fonts as a font-loading optimization.
- **`new-modules.css` example extended** with sections for Tooltip, Post Filter, Gravity Forms, and Charts/Payment Button/Imagely, plus updated Composable Settings hints.
- **`divi-selectors.md`** adds a 5.8–5.11 module selector table (with verify-in-DevTools caveats) and the 5.11 `alignItems` class note.
- **4 new troubleshooting entries:** 5.8–5.11 module styles not applying, intermittent style disappearance (cache bugs fixed in 5.8/5.9), CSS linter false positives on nested selectors (fixed 5.8), WooCommerce 11.0 Shop rendering (fixed 5.11).
- **Config:** template default `divi_version` bumped `"5.6"` → `"5.11"`; `last_research` bumped to `2026-08-26`. All agents and commands reference 5.11 as current.

### v2.3.0 (June 12, 2026)

- **New:** `/divi5-toolkit:responsive` command — verifies a page works across real device sizes instead of trusting that media queries exist.
  - **Live mode** (when a Chrome DevTools MCP or Playwright MCP server is connected): drives a real browser through a 9-viewport device matrix — 360×800 small Android, 390×844 iPhone 14/15, 430×932 Pro Max, 844×390 phone landscape, 810×1080 iPad portrait, 1024×768 iPad landscape, 1366×768 laptop, 1920×1080 widescreen, 2560×1440 ultrawide — screenshotting each size and probing for horizontal overflow (with the offending `et_pb_*` elements named), broken column stacking, unusable navigation, touch targets below the 24px AA floor / 44px recommendation, illegible text, and fixed-header problems at short viewports. Spot-checks 1px either side of each active Divi breakpoint.
  - **Static mode** (no browser server / CSS-only input): scans for 13 responsive risk patterns — media queries misaligned with the project's actual Divi breakpoint widths, fixed widths without `max-width` guards, `100vw` scrollbar traps, `100vh` mobile URL-bar issues (suggests `svh`/`dvh`), vw-only font sizes that ignore user zoom, absolute positioning with fixed offsets, missing table/code overflow handling, and more.
  - Resolves the project's *actual* breakpoint widths (Divi defaults vs. customized) before judging media-query alignment; reads `active_breakpoints`, `divi_version`, `accessibility_level`, `css_prefix`.
  - Cross-wired into the suite: `/diagnose` routes size-specific symptoms ("broken on my phone") to it, `/audit` offers it when Category C scores poorly, `/validate` and `/scaffold` suggest it as the verification step. New walkthrough in `docs/workflows.md`; full reference in `docs/usage.md`.
- **Updated:** README config "Read by" table corrected — now also lists `/diagnose` and `divi5-performance` as consumers of the keys they've read since v2.2.0.

### v2.2.2 (June 12, 2026)

Bug-fix release: cross-platform hook reliability, knowledge-base contradictions, and command correctness.

- **Fixed (critical, Windows):** `hooks/css-validate.sh` hard-required `python3`, which most Windows Git Bash setups don't have — under `set -e` the hook exited 127 on **every** Write/Edit. Windows backslash paths also broke the upward config-walk, so `auto_validate` never fired even where Python existed. Extraction now falls back jq → python3/python/py → sed, paths are normalized, the extension match is case-insensitive, and the script never exits non-zero. `hooks.json` now quotes `${CLAUDE_PLUGIN_ROOT}` (paths with spaces). New `.gitattributes` pins `*.sh` to LF so `core.autocrlf` can't corrupt the hook on Windows checkouts.
- **Fixed (knowledge base):** The css-patterns skill and `responsive-breakpoints-2025.md` presented the 2025-recommended *custom* widths (479/767/1023/1279/1536/1920) as Divi 5's native breakpoints, contradicting the compatibility skill and selector reference (real defaults: Phone 767 / Phone Wide 860 / Tablet 980 / Tablet Wide 1024 / Widescreen 1280 / Ultra Wide 2560). The skill now leads with the defaults; the reference clearly labels its values as opt-in customizations and documents the default↔recommended mapping; the `responsive-7-breakpoints.css` header warns accordingly.
- **Fixed (accessibility facts):** 44px touch targets were cited as WCAG 2.5.8 (Level AA) in 5 files. Correct citations: 44px is WCAG 2.1 SC 2.5.5 (AAA) / Apple HIG; SC 2.5.8 is the WCAG 2.2 AA **24px** floor. The accessibility agent now flags <24px as a violation and <44px as a recommendation.
- **Fixed (commands):** `/scaffold`'s hero used `min-height: clamp(60vh, 70vh, 90vh)` — a no-op that always computes to 70vh (now `clamp(480px, 70vh, 900px)`). `/diagnose` listed "ToolUseContext" as a Divi error signal (leaked from this plugin's own v2.1.6 hook-bug history). `/validate` and the `divi5-validator` agent shipped negative-lookahead regexes the Grep tool can't execute (replaced with locate-then-inspect guidance). `/convert`'s Conversions 8–9 were stranded after Step 7 (moved into Step 4). `/audit`'s score formula (`100 + sum`) ignored its own category weights — scoring is now per-category budgets (40/20/15/10/15) matching the report breakdown.
- **Improved:** `/generate` gained a "Read Project Config" step and now actually consumes `default_format`, `css_prefix`, `divi_version`, and `active_breakpoints` (the README config table had claimed this since v2.1.1); its variant example derives the class prefix instead of hard-coding `my-`.
- **Fixed (docs):** Template-copy instructions in README/`docs/configuration.md`/`docs/workflows.md`/`docs/usage.md` pointed at a root-level `templates/` directory that hasn't existed since v2.1.5 (now `plugins/divi5-toolkit/templates/`). `CLAUDE.md`'s test command still showed the pre-v2.1.5 `--plugin-dir` path. README's "researches weekly" claim corrected to on-demand. Agents' in-plugin file references now use `${CLAUDE_PLUGIN_ROOT}` per convention.
### v2.2.1 (May 27, 2026)

- **Doc sweep — catch up older surfaces to v2.2.0.** The v2.2.0 release pass updated the actively maintained docs (README, STATE, `docs/usage`, `docs/configuration`, `docs/workflows`) and the two refreshed SKILL.md files, but left some surfaces behind. v2.2.1 closes those gaps:
  - **`CLAUDE.md`** — "currently 5.2" → "currently 5.6"; architecture diagram's `skills/` line now lists `divi5-performance` alongside the two existing skills.
  - **`docs/troubleshooting.md`** — 5 new entries covering Loop Builder query/template scoping issues, 5.6 module styles not applying (Timeline, Breadcrumbs, SVG, TOC, Instagram Feed), Contact Form 7 Styler unstyled fields, and Core Web Vitals failures (routed to the `divi5-performance` agent).
  - **9 older agent/command files** — `divi5-validator`, `divi5-researcher`, `divi5-accessibility` agent descriptions now reference Divi 5.6, 5.3 pseudo-class editing, 5.5 Aspect Ratio/Framing. The accessibility agent's focus check notes 5.3's native focus design tabs make no-code focus styling the preferred path. The 6 older commands (`audit`, `generate`, `validate`, `convert`, `research`, `scaffold`) bump default `divi_version` to 5.6, expand their "Builder-Native Alternatives" sections to list Composable Settings (5.2+), pseudo-class editing (5.3+), and Aspect Ratio/Framing (5.5+), and reference `/diagnose` and the `divi5-performance` agent as escalation paths.
  - **`skills/divi5-css-patterns/references/divi-selectors.md`** — added Contact Form 7 Styler row to the Forms & Utility table; new section for the 5.6 modules with selectors and a cross-reference to `new-modules.css`.
  - **`skills/divi5-css-patterns/examples/woocommerce.css`** header cross-references `loop-builder.css` for product card grids.
  - **`skills/divi5-css-patterns/examples/accessibility.css`** header notes 5.3 native focus pseudo-class editing as the preferred path over custom CSS focus ring overrides.
- **No new features, no breaking changes.** Pure content catch-up after v2.2.0. Plugin still validates with `claude plugin validate .`.

### v2.2.0 (May 27, 2026)
- **New:** `divi5-performance` skill — Core Web Vitals (LCP, INP, CLS), Critical CSS strategy, Dynamic CSS pipeline, Inline Stylesheets, local font loading with `size-adjust`/`ascent-override` for CLS prevention, lazy-loading background images, cache plugin compatibility matrix. Includes `examples/critical-css.css` (hand-crafted critical CSS template), `examples/font-loading.css` (local @font-face pattern), and `references/core-web-vitals.md` (full LCP/INP/CLS reference with Divi-specific causes and fixes).
- **New:** `divi5-performance` agent — Performance auditor that triggers on Core Web Vitals mentions, slow page reports, render-blocking flags, or cache plugin conflicts. Reads Lighthouse / PSI output, project CSS, or Divi settings and returns prioritized fixes.
- **New:** `/divi5-toolkit:diagnose` command — Diagnostic dispatcher. Paste a symptom, error, or "this isn't working" description; routes to the right specialist (error-learner, validator, performance, accessibility, compatibility) and returns root cause + fix with paste location.
- **New:** 3 CSS examples in `divi5-css-patterns/examples/`:
  - `loop-builder.css` — Loop Builder CSS Grid layouts (cards, masonry, product overlay, horizontal list, pagination)
  - `forms.css` — Divi 5.3 form module styling with `:checked`/`:focus`/`:active` pseudo-class equivalents, custom checkboxes/radios, Contact Form 7 Styler integration
  - `new-modules.css` — Styling for the 5 new Divi 5.6 modules: Timeline (vertical + horizontal), Breadcrumbs, SVG (currentColor + stroke patterns), Table of Contents (sticky sidebar + smooth scroll), Instagram Feed (responsive grid + hover overlay)
- **Updated knowledge base:** Target version bumped from Divi 5.2 → **Divi 5.6** (current as of May 25, 2026). Both skill files (`divi5-css-patterns`, `divi5-compatibility`) now document:
  - **5.3 (April 24, 2026):** Pseudo-class editing modes (`:checked`/`:focus`/`:active`), Contact Form 7 Styler module, Nested Option Presets, harmonized form field options. 69 bug fixes.
  - **5.4:** Sizing Variable Generator (clamp() automation), Relative Colorscheme Generator (HSL-based color systems).
  - **5.5 (May 12, 2026):** Aspect Ratio + Framing on all images (CLS prevention), Image Presets, SVG sanitization, composable settings for image option groups, AI Agent canvas tools. 58 bug fixes.
  - **5.6 (May 25, 2026):** Five new modules (Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed), Color Scale + Color Harmony Generators, decimal Section Divider, full CSS track values in Grid Auto Columns/Rows. 109 changes total.
- **Updated:** Composable Settings Compatibility table now lists 5.3–5.5 builder-native equivalents. Use builder pseudo-class tabs (5.3), Aspect Ratio (5.5), Framing (5.5), and Nested Presets (5.3) before reaching for custom CSS.
- **Updated:** `templates/divi5-toolkit.local.md` default `divi_version` bumped to `"5.6"`. `last_research` bumped to `2026-05-27`.

### v2.1.7 (April 13, 2026)
- **Fixed (critical):** The `PostToolUse` Write/Edit hook was a `prompt`-type hook that asked an LLM to "stay silent for non-CSS edits." LLMs are unreliable at returning empty output — they kept narrating their decision (e.g. *"This change is not CSS-related and does not trigger the validation condition"*), which Claude Code surfaced as a blocking message and stopped continuation on every non-CSS Edit/Write across every project that had the plugin enabled. Replaced with a deterministic `command`-type hook (`hooks/css-validate.sh`) that filters by file extension in shell and only emits output when the edited file actually ends in `.css`/`.scss`/`.sass`/`.less` AND the project's `.claude/divi5-toolkit.local.md` sets `auto_validate: true`. No more false positives on HTML, PHP, Markdown, JSON, etc.
- **Behavior change:** Inline `<style>` blocks and `style=""` attributes inside HTML/PHP files no longer trigger auto-validation. The previous prompt-based hook claimed to support this but couldn't do so reliably. Run `/divi5-toolkit:validate` manually if you want inline styles checked.
- **Action required:** If you already had v2.1.5 or v2.1.6 enabled, run `claude plugin marketplace update divi5-local` (or restart Claude Code) to pick up the fix.

### v2.1.6 (April 12, 2026)
- **Fixed (critical):** Removed the `SessionStart` entry from `hooks/hooks.json`. Claude Code's `prompt`-type hooks require a `ToolUseContext`, which doesn't exist before any tool has been called, so the hook was firing a `ToolUseContext is required for prompt hooks. This is a bug.` error every time a session started in a project with the plugin enabled. The hook only ever provided two nice-to-have notifications (stale `last_research`, outdated `divi_version`); both are still documented in `docs/workflows.md` and `docs/configuration.md`. The `PostToolUse` hook is unaffected — it has a tool context by design.
- **Updated:** README config "Read by" table no longer claims that `divi_version` and `last_research` are read by a SessionStart hook. They're now read only by `divi5-researcher` and the consuming commands.
- **Updated:** STATE.md hook count (was "1 file, 2 event handlers", now "1 file, 1 event handler").
- **Action required:** If you already had v2.1.5 enabled in a project, run `claude plugin marketplace update divi5-local` (or restart Claude Code) to pick up the fix.

### v2.1.5 (April 13, 2026)
- **Fixed (critical, breaking for `--plugin-dir` users):** Restructured the repo so the plugin lives in `plugins/divi5-toolkit/` instead of the repo root. Verified against the official Anthropic plugin marketplace docs: a directory-source plugin must live in a subdirectory of the marketplace root, not at the marketplace root itself. The `source: "./"` form attempted in v2.1.4 was rejected by Claude Code's loader even though the schema technically allowed it, because the plugin's `.claude-plugin/plugin.json` and the marketplace's `.claude-plugin/marketplace.json` cannot coexist in the same `.claude-plugin/` directory.
- **Fixed:** `marketplace.json` schema errors caught by `claude plugin validate`:
  - Removed top-level `$schema` field (not in the schema).
  - Moved top-level `description` into `metadata.description` (description at root is not allowed).
- **New:** `claude plugin validate .` now passes for the marketplace.
- **Breaking:** Per-session loading via `--plugin-dir` now requires the subdirectory path:
  ```bash
  # v2.1.4 and earlier (broken)
  claude --plugin-dir "/path/to/Divi5-ToolKit"
  # v2.1.5 and later
  claude --plugin-dir "/path/to/Divi5-ToolKit/plugins/divi5-toolkit"
  ```
- **NOT breaking:** Per-project and global marketplace loading via `extraKnownMarketplaces` is unchanged. Users still point at `/path/to/Divi5-ToolKit` (the marketplace root). Claude Code reads `.claude-plugin/marketplace.json` from there and follows the `source: "./plugins/divi5-toolkit"` reference automatically.
- **Updated:** README directory tree shows the new layout. Installation section, workflows.md, and troubleshooting.md all updated with the new `--plugin-dir` path.
- **Updated:** CLAUDE.md architecture diagram reflects the subdirectory structure. Versioning checklist updated.

### v2.1.4 (April 13, 2026, broken)
- **Attempted:** First attempt at adding `marketplace.json` for persistent loading. Used `source: "./"` (plugin = marketplace root) and an incorrect top-level schema. Rejected by `claude plugin validate` and by Claude Code's loader. Superseded by 2.1.5.

### v2.1.3 (April 13, 2026)
- **Attempted (broken):** Tried to add `marketplace.json` for persistent loading. File was placed at the wrong path and used the wrong schema. v2.1.4 supersedes this — do not use 2.1.3.
- **New:** README **Installation** section now documents three loading approaches: per-session (`--plugin-dir`), per-project (`extraKnownMarketplaces` in `.claude/settings.local.json`), and global (same JSON in `~/.claude/settings.json`). Includes the exact JSON schema and gitignore rule for keeping absolute paths out of git.
- **Updated:** `docs/workflows.md` First-Time Setup workflow now shows the marketplace approach as the recommended persistent setup.
- **Updated:** `docs/troubleshooting.md` "Slash commands don't autocomplete" entry now lists missing `marketplace.json` and missing `extraKnownMarketplaces` registration as causes.
- **Updated:** `CLAUDE.md` versioning checklist now requires keeping `marketplace.json` version in sync with `.claude-plugin/plugin.json` version on every release.

### v2.1.2 (April 12, 2026)
- **New:** `docs/usage.md` — comprehensive reference for every command (purpose, args, example, output, tools used), every agent (triggers, behavior, model, output), every skill (activation triggers, content), every hook, every CSS example, and every template.
- **New:** `docs/configuration.md` — every setting explained with rationale, plus 6 recommended config presets (solo developer, agency, government/healthcare, WooCommerce store, prototype, legacy 5.0/5.1 project).
- **New:** `docs/workflows.md` — 10 step-by-step scenarios: first-time setup, landing page from scratch, Divi 4 → 5 migration, inherited project audit, dark mode toggle, WooCommerce product grid, off-canvas menu, WCAG AA compliance, debugging "styles not applying", knowledge base refresh.
- **New:** `docs/troubleshooting.md` — FAQ + diagnostic steps covering plugin issues, Divi CSS issues, builder issues, plugin conflicts (WP Rocket, LiteSpeed, Autoptimize, Wordfence), migration issues, performance, and accessibility. Plus a 12-question general FAQ.
- **New:** README **Quickstart** section — get up and running in 4 commands.
- **New:** README **Documentation** section — links into the new `docs/` directory.
- **Updated:** README directory tree now shows `docs/`, `CLAUDE.md`, and `STATE.md`.

### v2.1.1 (April 12, 2026)
- **Fixed:** Three v2.1.0 config keys (`accessibility_level`, `flag_composable_alternatives`, `scaffold_style`) were defined in the template but not actually consumed by any command or agent. Now wired into `/validate`, `/audit`, `/convert`, `/scaffold`, and the `divi5-accessibility` agent. Each consuming file reads `.claude/divi5-toolkit.local.md` in a "Read Project Config" step.
- **New:** `accessibility_level: aaa` adds stricter WCAG 2.1 AAA thresholds (7:1 contrast for normal text, ≥2px focus rings, hover-animation rules). `accessibility_level: off` skips accessibility checks entirely.
- **New:** `CLAUDE.md` — developer guide for working ON the plugin (architecture, conventions, versioning, naming).
- **New:** `STATE.md` — project state snapshot with component inventory.
- **New:** "User Config Schema" policy in CLAUDE.md — every key in the template MUST be consumed somewhere; orphan keys are a bug.
- **New:** "Product Name vs. Page Builder" naming convention table in CLAUDE.md, documenting the three intentional forms (`divi5-toolkit` / `Divi5 Toolkit` / `Divi 5`).
- **New:** "When to Research" usage policies on `/generate`, `/scaffold`, and `divi5-accessibility` — bounds when WebSearch/WebFetch should be used.
- **Updated:** README config block now lists all 10 settings with a "Read by" table mapping each to its consumer.
- **Updated:** Cross-references between commands and agents (validate ↔ validator, convert/audit ↔ validate, scaffold ↔ audit, accessibility agent ↔ accessibility.css example).
- **Updated:** Skill `description` fields expanded with richer auto-activation triggers.
- **Updated:** All CSS example file headers standardized (paste location, apply target, reduced-motion note, consistent arrow notation).
- **Updated:** Both reference files (`divi-selectors.md`, `unit-conversions.md`) now back-link to their parent skill.
- **Fixed:** README directory tree referenced a nonexistent `unit-conversions.md` under `css-patterns/references/`. Removed.
- **Fixed:** `/generate` referenced "v5.1+" — corrected to "v5.2+".

### v2.1.0 (April 12, 2026)
- **New:** `/scaffold` command — generate complete page section templates (hero, pricing, FAQ, CTA, off-canvas menu, popup modal, WooCommerce grid, and 10 more)
- **New:** `/audit` command — whole-project CSS audit with scoring (A-F grade), category breakdown, and prioritized fix list
- **New:** `divi5-accessibility` agent — WCAG 2.1 AA checker for focus indicators, color contrast, touch targets, reduced motion, semantic elements
- **New:** Animation patterns example (fade, slide, scale, stagger, hover effects with `prefers-reduced-motion`)
- **New:** Dark mode pattern example (system-aware with manual toggle)
- **New:** WooCommerce patterns example (product grids, cards, cart, checkout, Loop Builder)
- **New:** Accessibility CSS example (focus indicators, skip links, screen reader utilities, high contrast mode)
- **Updated:** Full Divi 5.2 support — Composable Settings, Canvas system, Loop Builder, Interaction Builder, Page Manager
- **Updated:** Validate command — 4 new checks: focus indicators, reduced motion, Composable Settings opportunities, hardcoded colors
- **Updated:** Generate command — now suggests Composable Settings alternatives and includes accessibility notes
- **Updated:** Convert command — adds accessibility fixes and flags Composable Settings opportunities
- **Updated:** Error learner — 6 new error patterns (transform corruption, box-shadow hover, loop CSS, Canvas issues, Composable Settings, focus indicators)
- **Updated:** Hooks — smarter CSS-only file filtering, Divi version upgrade notification, accessibility hints
- **Updated:** CSS patterns skill — Composable Settings docs, Canvas system patterns, Loop Builder patterns, expanded best practices
- **Updated:** Compatibility skill — 5.2 bug fixes reference, Composable Settings compatibility table

### v2.0.0 (March 18, 2026)
- Major overhaul with verified Divi 5.1 knowledge base

### v1.0.1
- Upgrade frontmatter to latest Claude Code protocols

### v1.0.0
- Initial release

## Community Resources

- [Elegant Themes Help Center](https://help.elegantthemes.com)
- [Divi 5 Update Status (official changelog)](https://help.elegantthemes.com/en/articles/9973580-divi-5-update-status)
- [Divi Changelog (per-version dates)](https://www.divichangelog.com/divi-update/divi-5)
- [Divi 5 Changelog](https://victorduse.com/divi-5-changelog/)
- [Components in Divi 5](https://help.elegantthemes.com/en/articles/17438180-components-in-divi-5)
- [Custom CSS Troubleshooting Guide](https://help.elegantthemes.com/en/articles/13479939-how-to-troubleshoot-and-fix-custom-css-issues-in-divi-5)
- [Composable Settings](https://www.elegantthemes.com/blog/theme-releases/composable-settings)
- [Canvas System Guide](https://help.elegantthemes.com/en/articles/13249775-divi-5-canvases-off-canvas-menus-popups-canvas-portals)
- [WooCommerce + Divi 5](https://www.elegantthemes.com/blog/divi-resources/woocommerce-and-divi-5-the-complete-ecommerce-guide)
- [Divi 5 Accessibility Testing](https://www.elegantthemes.com/blog/divi-resources/testing-accessibility-attributes-with-divi-5)
- [WP Zone CSS Guide](https://wpzone.co/the-divi-css-and-child-theme-guide/)
- [Quiroz.co Snippets](https://quiroz.co/divi-tutorials-much/divi-snippets-css-php/)
- [D5 Dev Tool](https://github.com/elegantthemes/d5-dev-tool)
- [D5 Extension Examples](https://github.com/elegantthemes/d5-extension-example-modules)

## License

MIT
