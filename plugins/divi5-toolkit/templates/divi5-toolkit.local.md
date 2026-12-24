---
# Divi5 Toolkit Configuration
# Run /divi5-toolkit:setup to generate this file with detected values,
# or copy it to .claude/divi5-toolkit.local.md in your project by hand

# Validation Mode
# - advisory: Report issues as warnings, allow proceeding
# - strict: Report issues as errors, block incompatible CSS
validation_mode: advisory

# Default Output Format
# - theme-options: Global CSS for Divi > Theme Options (no tags)
# - code-module: Page-specific CSS with <style> tags
# - child-theme: Standard CSS file for child theme
# - free-form: Per-element CSS using selector keyword
default_format: theme-options

# Auto-Validate CSS
# When true, automatically validates CSS files after Write/Edit
auto_validate: true

# Last Research Date
# Auto-updated by divi5-researcher agent
last_research: 2026-12-24

# Divi Version
# Track which Divi version this project targets
# Supported: "5.0" through "5.21"
# 5.3 added: Contact Form 7 module, pseudo-class editing (:checked/:focus/:active),
#           Nested Option Presets, harmonized form fields
# 5.4 added: Sizing Variable Generator, Relative Colorscheme Generator
# 5.5 added: Aspect Ratio + Framing on all images, Image Presets, SVG sanitization
# 5.6 added: Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed modules,
#           Color Scale + Color Harmony Generators
# 5.7 added: Gradient Variables, gradient/image text fills, text-stroke
# 5.8 added: Workspaces, Tooltip module
# 5.9 added: Variable Fonts, new typography controls, CSS Grid Editor
# 5.10 added: Post Filter + Post Filter Item modules, native lazy loading
# 5.11 added: Charts, Gravity Forms, Imagely Gallery, Payment Button modules
# 5.12 added: AI Agents, backdrop blur/invert/sepia Filters, presets emit classes on frontend
# 5.13 added: LayoutStyle unit parity, migrated Free-Form CSS on frontend, Contact Form Show Labels
# 5.14 added: Show Labels on Email Optin/Comments, Column CSS beats phone gutter rules
# 5.15 added: Components + Slot module (global modules became Components)
# 5.16 added: multi-select/bulk editing, Menu Collapsible Mobile Menu
# 5.17 added: Icon Manager (custom SVG/icon-font collections), WOFF2 native icons
# 5.18 added: Variable Math + nested variables (calc/clamp in fields), presets omit CSS IDs
# 5.19 added: Divi Notes; 5.19.1 Static positioning option
# 5.20 added: Variable Groups & Modes, stacked-preset priority fix; 5.20.1 Toggle Mode interactions
# 5.21 added: container query + svh/lvh/dvh units, Accordion closed state, shared CSS cache
# Tip: /divi5-toolkit:setup reads this from wp-content/themes/Divi/style.css
divi_version: "5.21"

# Project Design Tokens (optional)
# Define your project's CSS variable prefix
css_prefix: my

# Active Breakpoints
# Which of Divi 5's 7 breakpoints are enabled for this project
# Read by: /generate, /scaffold, /responsive
# Default: phone (767px), tablet (980px), desktop (base)
# Optional: phone-wide (860px), tablet-wide (1024px), widescreen (1280px), ultra-wide (2560px)
active_breakpoints:
  - phone
  - tablet
  - desktop

# Accessibility Level
# Read by: /validate, /audit, divi5-accessibility agent
# - aa: WCAG 2.1 Level AA (recommended minimum, 4.5:1 contrast for normal text)
# - aaa: WCAG 2.1 Level AAA (stricter — 7:1 contrast, 2px focus rings, animation rules)
# - off: Skip accessibility checks entirely
accessibility_level: aa

# Composable Settings Awareness (Divi 5.2+)
# Read by: /validate (Check 13), /convert (Conversion 9), /audit (opportunities section)
# When true, the toolkit flags CSS that could be replaced by Divi 5.2 Composable Settings
# in the builder. Set to false to suppress these hints (e.g., on Divi 5.0 / 5.1 projects).
flag_composable_alternatives: true

# Scaffold Defaults
# Read by: /scaffold (Step 1)
# Default color scheme used by /scaffold when the user doesn't specify one.
scaffold_style: light  # "light" | "dark" | "brand"

# Learned Errors (auto-populated by divi5-error-learner)
learned_errors: []

# Research Notes (auto-populated by divi5-researcher)
research_notes: |
  Initial plugin setup. Run /divi5-toolkit:research for latest Divi 5 info.
---

# Divi5 Toolkit - Project Configuration

This file stores project-specific settings for the Divi5 Toolkit plugin.

## Quick Reference

### Commands
- /divi5-toolkit:setup - Create or refresh this config with auto-detected values
- /divi5-toolkit:selector - Look up the right selector for any Divi module/sub-element
- /divi5-toolkit:generate - Generate Divi 5-ready CSS
- /divi5-toolkit:validate - Validate CSS compatibility
- /divi5-toolkit:convert - Convert CSS to Divi 5 format
- /divi5-toolkit:diagnose - Diagnose a Divi 5 symptom/error and return a root cause + fix
- /divi5-toolkit:research - Research latest Divi 5 updates
- /divi5-toolkit:scaffold - Generate complete page section templates
- /divi5-toolkit:audit - Run full project CSS audit
- /divi5-toolkit:responsive - Check a page across device sizes (live browser or static CSS analysis)

### CSS Integration Methods (Divi 5)
1. **Theme Options** — Divi > Theme Options > Custom CSS (global, no tags)
2. **Page-Level CSS** — Page Settings > Advanced > Custom CSS
3. **Free-Form CSS** — Module > Advanced > Custom CSS > Free-Form (uses `selector` keyword)
4. **Module Elements** — Module > Advanced > Custom CSS > Title/Body/etc. (properties only)
5. **Code Module** — Add Code Module, wrap in `<style>` tags
6. **Custom HTML Wrappers** — Module > Advanced > HTML > Before/After
7. **Child Theme** — child-theme/style.css
8. **Composable Settings (5.2)** — toggle any design option on any sub-element in the builder

### Adding Classes in Divi 5
Go to **Advanced > Attributes** (not the old CSS ID & Classes field).

### Key Patterns
- Button overrides: `body .et_pb_button { ... !important; }`
- Use custom classes, not numbered selectors (`.et_pb_text_0`)
- CSS variables in `:root` for global scope
- Use `clamp()` for fluid responsive values (or the 5.4 Sizing Variable Generator)
- Check Composable Settings before writing CSS (Divi 5.2+)
- Set Aspect Ratio on images for CLS prevention (Divi 5.5+)
- Use pseudo-class editing in the builder for :checked/:focus/:active (Divi 5.3+)
- Use Gradient Variables instead of repeated linear-gradient() values (Divi 5.7+)
- Use the CSS Grid Editor before writing grid-template-* CSS (Divi 5.9+)
- Use Design > Filters for backdrop blur / invert / sepia (Divi 5.12+)
- Include `prefers-reduced-motion` with animations
- Add `:focus-visible` styles for keyboard navigation

## Project Notes

Add project-specific notes here...
