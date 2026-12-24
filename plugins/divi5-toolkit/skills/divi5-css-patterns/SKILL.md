---
name: Divi 5 CSS Patterns
description: Use this skill when writing CSS for Divi 5 / Divi 5.21, styling Divi modules (buttons, sections, rows, blurbs, toggles, forms including the 5.3 Contact Form 7 Styler and 5.11 Gravity Forms module), the newer modules (Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed, Tooltip, Post Filter, Charts, Payment Button, Imagely Gallery), working with Free-Form CSS and the `selector` keyword, overriding `.et_pb_*` classes, setting up design tokens or dark mode, using the 5.4 Sizing Variable Generator or Relative Colorscheme Generator, the 5.7 Gradient Variables and text effects (text-stroke, gradient/image text fills), the 5.9 Variable Fonts and CSS Grid Editor, the 5.12 backdrop-blur / invert / sepia Filters, the 5.13 Contact Form Show Labels and Slider swipe controls, the 5.15 Components + Slot module (global modules became Components), the 5.16 Collapsible Mobile Menu, the 5.17 Icon Manager, the 5.18 Variable Math and nested variables (calc/clamp/min/max in builder fields), the 5.19.1 Static positioning option, the 5.20 Variable Groups & Modes and 5.20.1 Toggle Mode interactions (native light/dark theming), applying the 5.5 Aspect Ratio / Framing settings, adding animations with reduced-motion, styling WooCommerce with Divi, the 5.3 pseudo-class editing modes (:checked, :focus, :active), Nested Option Presets, building accessible layouts, or developing a Divi child theme. Provides CSS patterns, class naming conventions, selector specificity guidance, Composable Settings alternatives, Canvas and Loop Builder patterns (including 5.10 front-end Loop Filters), and full example files for buttons, design tokens, animations, dark mode, WooCommerce, accessibility, forms, Loop Builder, and the 5.6–5.11 new modules.
user-invocable: false
---

# Divi 5 CSS Development Patterns

## Overview

**Divi 5** (released February 26, 2026, current version 5.21.0 as of December 22, 2026 — weekly-to-biweekly release cadence) is a complete architecture overhaul:
- **React 18-based Visual Builder** — no Shadow DOM, standard DOM with `et_pb_*` classes
- **Flexbox-first layout** — sections, rows, columns use Flexbox by default
- **Native CSS Grid support** — convertible from Flexbox in builder; 5.6 added full CSS track values (`grid-auto-columns`, `grid-auto-rows`); 5.9 added a visual **CSS Grid Editor**
- **Design Variable Manager** — 7 variable types (Colors, Fonts, Numbers, Images, Text, Links, and Gradients from 5.7); 5.18 added nested variables + variable math (`calc()`/`clamp()`/`min()`/`max()` in builder fields); 5.20 added **Variable Groups & Modes** (alternate value sets such as light/dark, assigned per element)
- **Preset System** — Option Group, Element, Stacked, and Nested presets. 5.3 added **Nested Option Presets** (presets within presets, e.g., CTA > Button > Border)
- **Components (5.15)** — global modules became Components: shared by default, per-setting "Make Editable on Instances" overrides, nestable, plus a **Slot** module for instance-specific content
- **Block-based storage** — JSON format, no shortcodes
- **7 responsive breakpoints** — 3 active by default, 4 optional
- **Dynamic CSS** — 94% smaller stylesheets, per-page CSS generation. Per-module components combine into a unique per-page stylesheet.
- **Critical CSS + Inline Stylesheets** — auto-extracted above-the-fold CSS inlined; non-critical deferred. Together they eliminate render-blocking CSS.
- **Composable Settings (5.2)** — toggle any design option on any sub-element, reducing CSS needs
- **Canvas System** — local/global canvases for off-canvas menus, popups, staging areas
- **Canvas Portal Module** — inject canvas content at specific layout locations
- **Interaction Builder** — cross-canvas interactions with Click, Mouse, Viewport, Load triggers
- **Loop Builder** — native repeating content loops with CSS Grid for dynamic layouts
- **Page Manager** — create/edit/duplicate/delete pages without leaving the builder
- **Divi AI Agents (5.12)** — natural-language agents inside the builder that build layouts, edit modules, update design settings, create pages, manage menus, and edit Theme Builder templates (5.13 added in-chat approval tokens for page updates / menus / font installs; 5.13.1 refreshed the models; 5.15 added component tools; 245 agent tools as of 5.19.1). The official **Divi MCP** has shipped (announced December 23, 2026; per the announcement, not field-verified): free, 170+ tools and 35+ skills for external clients such as Claude Code. It needs WordPress 6.9+, an administrator account, HTTPS (local sites exempt) and application passwords; enable it at Divi > Divi MCP. Changes such as replacing a layout or site settings need approval. It can read and replace page custom CSS, update module custom CSS and clear generated CSS files; it can read Additional CSS but lists no tool that changes it. Third-party Divi 5 MCP servers also exist: DiviFlash MCP, MCP for Divi 5 (Divi Cake), DiviOps, Novamira, Wiplink, and Respira. The README lists them. They complement this toolkit: agents act inside the Visual Builder, this plugin works on your CSS files, child theme, and CI from the terminal.

## Divi 5.3 – 5.21 Additions (Use Builder First)

The skill auto-activates for any Divi CSS task, but many things that previously required custom CSS now have native equivalents. Reach for these first:

### 5.3 (April 24, 2026) — Form overhaul
- **Pseudo-class editing modes**: design tabs now expose `:checked`, `:focus`, `:active` directly. Style field focus rings, checked checkboxes, and active states in the builder — no custom CSS for these.
- **Harmonized field options** across all form-based modules (Contact Form, Email Optin, Login, Signup).
- **New checkbox and radio field groups** with preset support — style once, apply across forms.
- **Contact Form 7 Styler module** — renders + styles CF7 inside Divi with full design controls. Use this instead of writing CF7 CSS manually.
- **Nested Option Presets** — presets within presets. Common sub-options (e.g., `Call To Action > Button > Border`) now support presets.

### 5.4 — Variable Generators
- **Sizing Variable Generator** — automates fluid responsive sizing via `clamp()`. Use this instead of hand-writing clamp() for every type scale.
- **Relative Colorscheme Generator** — HSL-based color systems. Generates derivative shades from a single base color.

### 5.5 (May 12, 2026) — Image overhaul
- **Aspect Ratio settings** on every image element — eliminates CLS by reserving space before the image loads. **Always set this on image modules.**
- **Framing settings** — reposition cropped images within their aspect ratio (object-fit + object-position via builder).
- **Image Presets** — preset support across all modules with images.
- **SVG sanitization** for inline SVG (paves way for 5.6 SVG module).
- **Composable settings for image option groups** — set image-specific options on any module containing an image.

### 5.6 (May 25, 2026) — Five new modules
- **Timeline** — vertical/horizontal event chronologies. Pairs with Loop Builder.
- **Breadcrumbs** — navigation hierarchy. Great for Theme Builder templates. (Note: Home Link uses dedicated Home Link settings, NOT the general breadcrumb link styling.)
- **SVG** — inline SVG with native stroke and width settings.
- **Table of Contents** — auto-generates from page headings.
- **Instagram Feed** — image gallery sourced from Instagram.
- **Color Scale Generator** — systematic color derivative creation.
- **Color Harmony Generator** — tetradic, triadic, analogous color relationships.
- **Fixed**: decimal values in Section Divider Horizontal Repeat (0.6x); grid track values beyond single numerics; global number/font variables on frontend; responsive padding on columns with child modules.

### 5.7 (June 10, 2026) — Gradient overhaul + text effects
- **New gradient picker panel** consolidating all gradient options.
- **Gradient Variables** — a 7th Design Variable type. Define gradients once, reuse site-wide. Use these instead of hand-writing `linear-gradient()` in multiple places.
- **Gradient and image text fills** — gradients can now fill and stroke text; images can fill typography. No more `background-clip: text` custom CSS for most cases.
- **Text-stroke controls** in the builder.
- **"Convert to variable"** option in right-click field menus; inherited variables display at reduced opacity.

### 5.8 (June 20, 2026) — Workspaces + Tooltip module
- **Customizable Workspaces** — save personalized Visual Builder configurations (panel layouts, docking, tabbed groups, color schemes, light/dark modes).
- **Tooltip module** — native tooltips with full design controls. Use instead of custom `::after`-based tooltip CSS.
- **Fixed**: false CSS linter errors on nested selectors without `&` in Free-Form CSS fields; cache bugs that made styles disappear intermittently.

### 5.9 (July 13, 2026) — Variable Fonts + CSS Grid Editor
- **Variable Fonts** — latest Google Fonts collection with variable-font axis controls (weight, width, slant, optical size).
- **New typography options** — drop caps, text-stroke, spacing controls, text direction, text columns, capitalization, hyphenation. Magazine-style layouts without custom CSS.
- **CSS Grid Editor** — visual interface for advanced grid layouts. Supports full start/end/span offset rules and number variables in the grid offset editor. Grid Editor layouts stay inside their container and work with the Loop Builder. Use this before writing `grid-template-*` custom CSS.

### 5.10 (August 11, 2026) — Loop Filters
- **Post Filter + Post Filter Item modules** — front-end searching, filtering, and reordering of Loop Builder results. Build filter forms that query post content, taxonomies, and custom fields; filter state lives in bookmarkable URL parameters.
- **Row-granular below-the-fold lazy loading** and deferred local MP4/WebM videos (load on scroll into view).
- **Fixed**: fluid breakpoint sizing in the Visual Builder (desktop 1025px, tablet-wide 981px, tablet 861px, phone-wide 768px preview widths); custom `class`/`style` attributes now merge instead of dropping duplicates; Theme Builder custom CSS on search results pages.

### 5.11 (August 15, 2026) — Four new modules
- **Charts** — interactive charts in nine formats with a tabular data editor.
- **Gravity Forms** — native Gravity Forms rendering + styling (Visual Builder preview, design controls for form output, validation, paging). Use this instead of writing Gravity Forms CSS manually.
- **Imagely Gallery** — NextGEN gallery module with Dynamic Assets-aware resource loading.
- **Payment Button** — PayPal/Stripe payment buttons with Button design parity.
- **Flexbox `alignItems` CSS classes** added to Column, Section, Row, and Group modules.

### 5.12 (September 4, 2026) — AI Agents + Filters
- **AI Agents** — natural-language automation inside the builder (layouts, module edits, design settings, pages, menus, Theme Builder templates; can use screenshots/websites as design references). Not a CSS feature, but it changes the answer to "should I write CSS for this?" — if an agent can set the option, it is a builder-native option.
- **Filters gained backdrop blur, invert, and sepia** with matching builder + frontend CSS. Glassmorphism panels (`backdrop-filter: blur()`) no longer need custom CSS.
- **Presets now emit CSS classes, interactions, and main-wrapper attributes** on the frontend wrapper — you can target `.et_pb_blurb.preset-class` reliably. Also fixed: a preset class no longer *overrides* the module's own Attributes class; both are output.
- **Contact Form** field Border / Box Shadow / Filters apply to the field wrapper (so wrapper-level custom CSS for those is unnecessary).
- **Fixed**: module-level background gradients could emit invalid CSS; Timeline Item responsive content; Post Filter Item responsive controls; Blog grid image dimensions; Portfolio image height targeting.

### 5.13 (September 14, 2026) — Maintenance + layout CSS parity
- **LayoutStyle unit coverage** expanded for `display`, gaps, and flex emission — unit values you set in builder layout fields now come through as written. Re-check custom CSS that was compensating for missing units.
- **Migrated Divi 4 Free-Form CSS now applies on the frontend** and matches the builder. After updating, remove any Theme Options duplicates you added as a workaround.
- **Contact Form → Show Labels** option; Label Text styles now apply to `<label>` elements. Don't hide/show labels with CSS.
- **Slider swipe-controls bar** — formatted slide counts, segmented progress, customizable swipe label — replaces hand-rolled slide counters.
- **Conditional Display** — hidden modules no longer load their runtime JS or extracted webfonts (a free performance win; see the performance skill).
- **Fixed**: Theme Builder header/footer content-area backgrounds bleeding into page content; preset custom IDs missing on the frontend; Group Carousel alignment for custom-width groups; Testimonial grid column count.
- **5.13.1 (September 18)** — Divi AI image/text/code models refreshed; AI image generation produces one image at a time.

### 5.14 (September 28, 2026) — Production-ready + CSS precedence fixes
- Elegant Themes declared the beta phases over (97 fixes).
- **Show Labels** extended to **Email Optin** and **Comments** — style labels in the builder instead of un-hiding them with CSS. **Post Slider** gained the swipe-controls bar (progress, slide count, swipe indicator).
- **Column Module Elements custom CSS now wins over the responsive block-row gutter and stacked-width rules on phone** (including block rows left at default flex). Re-test phone layouts where you added `!important` to win that fight.
- **Theme Options Custom CSS no longer loads in the Visual Builder's top window** — it styles the page canvas, not the builder UI. CSS that tweaked the builder chrome via Theme Options stops working (by design).
- Sticky-state Custom CSS now applies on custom post type pages.
- **Fixed**: Blog image height applied to the wrapper; Blurb grid column styles applied twice; Image module SVG logos with height/max-height; Contact Form Small Caps styling input text instead of labels; Google variable fonts rendering a fake italic; section dividers not inheriting an adjacent section's Global Color; Element Preset background image disappearing alongside a gradient; Map modules failing with Critical CSS enabled when body and Theme Builder Maps shared a parser ID.

### 5.15 (October 9, 2026) — Components + Slots
- **Global modules are now Components** — converted automatically, nothing to do. Every setting is shared by default; per setting, hover its label → link icon → **Make Editable on Instances** (selective sync). Detached values now **inherit the component's value** until overridden — before 5.15, unsyncing left the setting empty, so old global modules with unsynced design settings can render differently after updating.
- **Slot module** — Group-like container available only inside a Component; each instance fills it with its own modules. **Empty Slots output nothing on the frontend.** Has its own Attributes (ID, classes), semantic HTML tag, and CSS tab. Cannot sit inside another Slot or a Group Carousel.
- Components nest; local presets can be applied over a component's presets; the **Components Manager** edits/duplicates/deletes in the builder; components travel with layout exports. Editing requires the **Edit Global Items** role permission.
- **Frontend markup (field-verified on a live 5.20.1 site, 2026-12-21):**
  - A Component instance renders exactly like plain modules: **no wrapper element, class, or data attribute**.
  - Each instance gets its own order classes. Two instances of a row component rendered as `.et_pb_row_2` and `.et_pb_row_3`, with `.et_pb_text_1` and `.et_pb_text_2` inside.
  - Storage: `<!-- wp:divi/global-layout {"globalModule":<library id>,"blockName":"divi/row",…} -->`, and the children carry `syncNodeId` and `localAttrOverridePaths`.
- **Slot markup:** the block is `divi/global-slot` (with a `slotId`).
  - An **empty Slot renders nothing**.
  - A filled Slot renders `<div class="et_pb_global_slot_N et_pb_global_slot et_pb_group et_pb_module et_flex_group">`. Target `.et_pb_global_slot`, and `.et_pb_global_slot .et_pb_button` and so on inside it. Group styles apply too.
  - The Slot only exists inside a Component: adding one outside component editing is stripped on save.
- **CSS implications:** custom CSS inside a Component is a shared setting, so it applies to every instance unless you make it editable per instance.
  - Order classes differ per instance but renumber whenever the page changes, so don't key per-instance styling on them.
  - Instead, put a class in a per-instance editable Attributes field, or style through the Slot.
- **Fixed**: Module Elements custom CSS output for Post Filter / Post Filter Item; Background Patterns and Masks from Element / Background Option Group presets; preset-inherited background blend modes; custom z-index ignored while sticky; frontend styles breaking on an invalid character in a spacing value; Gallery Slider Image Design styles; Post Carousel title composable settings landing on the module wrapper.
- **5.15.1 (October 10)**: Blurb justify-content with min-height/height; Pricing Tables Vertical Gap 0 not applied; Tooltip now stays with its target on scroll; Contact Form mail-header injection fixed.

### 5.16 (October 16, 2026) — Multi-select + collapsible mobile menus
- **Menu → Collapsible Mobile Menu** for nested submenus. Use this instead of custom accordion-submenu CSS/JS in the mobile menu.
- Multi-select (Cmd/Ctrl+click), bulk editing, and Cmd/Ctrl+G (convert selection to a Module Group) are editor-only — no frontend change except the Group wrapper that grouping adds.
- Inherited values show gray and explicit values blue on button/checkbox options — a quick way to see what a preset supplies.

### 5.17 (October 22, 2026) — Icon Manager
- **Icon Manager** — import custom SVGs or WOFF2/WOFF/TTF/OTF icon fonts into collections, use them in every icon picker, export/import collections. Use this instead of enqueueing an icon font and overriding `.et-pb-icon` glyphs with CSS.
  - **Custom SVG icon markup (field-verified on a live 5.20.1 site, 2026-12-21):** the same `<span class="et-pb-icon">` as native icons, holding a zero-width-space glyph.
  - Divi draws the SVG as a CSS **mask** (`mask-image: url(…svg)`, `mask-size: contain`) filled with `background-color: var(--divi-icon-svg-color)`, sized by `width/height: var(--divi-icon-svg-size)`. The defaults are `currentColor` and `1em`.
  - So `color` and `font-size` style it like a font icon. The SVG's own fills are ignored (it's a single-color silhouette).
  - Override `--divi-icon-svg-color` / `--divi-icon-svg-size` for finer control. Native icons set `mask-image: none`.
- Native Divi icons now ship as **WOFF2**.
- **Fixed**: Gallery grid images too small on tablet/phone with gutter width 1; SVG module Sticky-state graphic; Theme Builder animated absolutely-positioned sections disappearing on tablet/phone; Vimeo empty space from fluid-wrapper padding.

### 5.18 (October 27, 2026) — Variable Math, nesting, combinations
- Type `{{` in supported text, URL, and CSS number fields to insert a variable chip. Number fields accept **variable math**: `Base Space / 2`, `Base Space + 0.5rem`, `Base Space * -1` (negative margin). `*` and `/` factors are unitless; `+` and `-` operands need units.
- Number variables nest inside other variables and inside **`calc()`, `clamp()`, `min()`, `max()`** — e.g. a heading size of `clamp([Heading Min], 7vw, [Heading Max])` entered directly in the field. This replaces most hand-written fluid type/spacing CSS (see Design Variable System below).
- Text variables combine with dynamic content and static text; variable exports include all dependencies; circular references are blocked.
- **Presets still emit interactions, main-wrapper attributes, and classes on the frontend wrapper, but preset CSS IDs and `id` custom attributes are now omitted** to prevent duplicate DOM IDs. This reverses 5.13's preset-ID emission — never target a preset-defined `#id`; set the ID on the module or use a class.
- **Fixed**: parallax background blend mode; sticky-state Custom CSS for Menu / Fullwidth Menu inside sticky parents; missing Gradient Position for Conical gradients; Contact Form grid columns applied twice; Filterable Portfolio custom CSS for filters/images; Menu font size ignoring the Customizer body size.
- **5.18.1 (October 28)**: Theme Additional CSS could load a second stylesheet that skipped Theme Builder layout styles; local heading underline styles failed to override presets; nested Icon modules inherited the parent's icon font.
- **5.18.2 (November 2)**: SVG module hover fill/stroke applied to the whole SVG; Responsive Video lost its aspect ratio on orientation change; gradient directions using Number variables; default row presets overriding local width.

### 5.19 (November 6, 2026) — Divi Notes
- **Divi Notes** — builder-only collaboration notes (assign, categorize, resolve, hand to the AI Agent). Never rendered on the frontend.
- Module links are focusable and open with Enter. Unnecessary MultiView and Waypoints script loading removed.
- **Fixed**: Accordion/Toggle body text color overrides; CTA ignoring a Button group preset icon; Image Force Fullwidth ignoring tablet/phone overrides; button backgrounds with gradient text effects; module-level flash of incorrect frontend styles; orphaned Slot modules after detaching Components.
- **5.19.1 (November 18)**: **Static** positioning option alongside Default — no more `position: static !important` overrides. Deleted components no longer render their local instances on the frontend. Fixed: flash of incorrect styles from global CSS variables loading late; cleared transform values generating invalid CSS that blocked other transforms; entrance animations conflicting with native CSS sticky; Element presets overriding Option Group presets; duplicate section CSS from overlapping default presets. Menu Text links accept video/pattern/mask backgrounds.

### 5.20 (December 3, 2026) — Variable Groups & Modes
- **Variable Groups** organize variables (e.g. "Cinema palette"); **Variable Modes** add alternate value columns (e.g. Light Mode / "after dark") for Colors, Numbers, Fonts, Gradients, Images, Links, and Text — each type has its own mode list.
- Assign a mode per element under **Variable Modes** (settings panel, top right, next to presets): **Inherit Parent**, **Global Default** (the starred column), a named mode, or **Component Default** on component instances. Children inherit, so a light card inside a dark section needs no CSS. Only variable-bound values switch — hard-coded hex values don't follow modes.
- **5.20.1 (December 5)** added **Toggle Mode / Add Mode / Remove Mode** interaction actions — a native theme switcher. This replaces most class-toggle dark-mode CSS + JS (see `examples/dark-mode.css`). The toggled state is **not persisted** (verified): reloading the page drops it. The frontend mechanism is documented under Design Variable System → Variable Groups & Modes below.
- **Stacked Option Group Presets (including their Free-Form CSS) now publish in authored priority order, negative priorities included.** If you compensated for a wrong cascade order with `!important` or extra specificity, re-test.
- Legacy CSS classes missing from Attributes settings restored; custom HTML attribute merging fixed; stray render attributes removed from Button presets; preset CSS targeting for Link wrappers fixed; stale/missing generated CSS cache files recovered.
- Heading module accepts Heading Text presets; Dropdown module gained separate menu animation options; Blurb icon links get accessible names; Group Carousel arrows respond to Enter/Space; WooCommerce loops gained featured/sale filters.
- Performance: global variables + Customizer typography cached on the frontend, WordPress block styles dropped on Divi-only pages, images removed at a breakpoint no longer downloaded there (see the performance skill).
- **Security**: layout imports could bypass uploaded-CSS sanitization and change custom CSS — update before importing third-party layouts.
- **5.20.1** also fixed custom CSS layering for sticky Theme Builder headers, missing excerpt styles when excerpts were generated before render, gradient images / translucent backgrounds on older iPads, and parallax gaps behind transparent headers.

### 5.21 (December 22, 2026) — Sizing units + design options
- **Container query units** in width settings and Global Number Variables; **`svh` / `lvh` / `dvh`** in sizing controls.
- **Accordions** can start with all items closed, and visitors can close the open item.
- **Contact Form** success and error messages have their own design options; **Gallery** Slider layout has arrow and dot color controls; the **Hero** module has separate Logo Image design controls.
- **Field-verified on a live 5.21.0 site, 2026-12-23:**
  - Button modules with icons switched off gained an `!important` `:hover` rule that sets side padding to `1em`, at specificity (1,0,0). Custom side padding on such a Button needs `#page-container` in its selector and `!important`; a separate `:hover` selector is not needed (see the compatibility skill).
  - Text modules with a set font size and default line height now print `line-height:var(--et_global_body_font_height,1.7em)` on `.et_pb_text_inner`.
  - The global heading and body `font-family` rules now end in `,Helvetica,Arial,Lucida,sans-serif`.

## CSS Integration Methods

### Method 1: Theme Options (Global Styles)
**Location:** Divi > Theme Options > Custom CSS
**Format:** Raw CSS without `<style>` tags
**Priority:** Loads after child theme — higher cascade priority

```css
:root {
  --custom-color: #2ea3f2;
}
```

### Method 2: Page-Level Custom CSS
**Location:** Page Settings > Advanced Tab > Custom CSS
**Scope:** Single page only

### Method 3: Module Custom CSS (Advanced Tab)
**Location:** Any element > Advanced Tab > Custom CSS
Organized into:
- **Module Elements** (Title, Body, Button, etc.) — accepts property declarations only, no selectors
- **Before / Main Element / After** — pseudo-element targeting
- **Free-Form CSS** — full rulesets with the `selector` keyword

### Method 4: Free-Form CSS (New in Divi 5)
Uses the `selector` keyword as a placeholder for the current element:

```css
selector h4 { color: red; line-height: 1.5; }
selector { display: grid; grid-template-columns: repeat(2, 1fr); }
selector:hover { transform: scale(1.02); }
```

Multiple CSS blocks can be added per module. This is the most powerful per-element styling method.

### Method 5: Code Module (Page-Specific)
**Location:** Add Code Module to page
**Format:** CSS wrapped in `<style></style>` tags

```html
<style>
.page-specific-style {
  background-color: var(--custom-color);
}
</style>
```

### Method 6: Custom HTML Wrappers (New in Divi 5)
**Location:** Advanced Tab > HTML option group
- **HTML Before** and **HTML After** fields
- Inject wrapper divs, data attributes, or helper markup around any element
- Available on every element (sections, rows, columns, modules)
- Often replaces Code Modules for structural wrapper needs

### Method 7: Semantic Elements (New in Divi 5)
**Location:** Advanced Tab > HTML option group > Element Type dropdown
Change any element's HTML tag: `section`, `nav`, `header`, `article`, `aside`, `footer`, `main`, `button`, etc.

### Method 8: Child Theme (Production)
**Location:** child-theme/style.css
**Note:** Divi's `cached-inline-styles` loads after child theme. Use `!important` or Theme Options CSS for higher priority.

### Method 9: Attributes Panel (Replaces CSS ID & Classes)
**Location:** Advanced Tab > Attributes
- The old "CSS ID & Classes" toggle is gone in Divi 5
- Supports: `id`, `class`, `aria-label`, `data-*`, `rel`, `title`, and any HTML attribute
- Existing D4 IDs/classes auto-migrate to this panel

## Adding Custom Classes in Divi 5

1. Select the module
2. Go to **Advanced Tab > Attributes**
3. Click **Add Attribute**
4. Set **Name** to `class`
5. Set **Value** to your class name(s)

## Selector Specificity for Divi Overrides

Divi applies many styles inline or with `!important`. To override:

### Standard Override Pattern
```css
/* May not work — too low specificity */
.et_pb_button {
  background-color: black;
}

/* Better — higher specificity */
body .et_pb_button {
  background-color: black !important;
}

/* Best — with custom class */
body .et_pb_button.custom-btn {
  background-color: black !important;
}
```

### Button Override Template
```css
body .et_pb_button {
  background-color: #000000 !important;
  border-radius: 0 !important;
  letter-spacing: 4px !important;
  text-transform: uppercase !important;
  font-family: 'Lato', Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  border: 1px solid #000000 !important;
}

body .et_pb_button:hover {
  background-color: #222222 !important;
  border-color: #222222 !important;
}
```

### Section Override Patterns
```css
.et_pb_section.custom-dark-section {
  background-color: #1d1f22 !important;
}

.et_pb_section.custom-dark-section h1,
.et_pb_section.custom-dark-section h2,
.et_pb_section.custom-dark-section p {
  color: #ffffff !important;
}
```

## Class Naming Convention

Use a unique prefix to avoid conflicts with Divi's classes:

| Pattern | Example | Purpose |
|---------|---------|---------|
| `{prefix}-btn` | `my-btn` | Button base |
| `{prefix}-btn--variant` | `my-btn--primary` | Button variant |
| `{prefix}-section--modifier` | `my-section--dark` | Section modifier |
| `{prefix}-card` | `my-card` | Component |

**Avoid numbered classes** (`.et_pb_text_0`, `.et_pb_text_1`) — they're positional and change when modules are reordered.

## Common Divi Module Selectors

### Structural Elements

| Module | Selector | Notes |
|--------|----------|-------|
| Section | `.et_pb_section` | Outer container |
| Fullwidth Section | `.et_pb_fullwidth_section` | Full-width variant |
| Row | `.et_pb_row` | Content row |
| Column | `.et_pb_column` | Grid column |
| Column (1/2) | `.et_pb_column.et_pb_column_1_2` | Half-width |
| Column (1/3) | `.et_pb_column.et_pb_column_1_3` | Third-width |
| Column (1/4) | `.et_pb_column.et_pb_column_1_4` | Quarter-width |

### Content Modules

| Module | Selector | Inner Selectors |
|--------|----------|-----------------|
| Text | `.et_pb_text` | `.et_pb_text_inner` |
| Button | `.et_pb_button` | (self-contained) |
| Image | `.et_pb_image` | `.et_pb_image_wrap` |
| Blurb | `.et_pb_blurb` | `.et_pb_blurb_content`, `.et_pb_blurb_container` |
| CTA | `.et_pb_promo` | `.et_pb_promo_description` |
| Heading | `.et_pb_module h1/h2/h3` | Use module prefix |
| Slider | `.et_pb_slider` | `.et_pb_slide`, `.et_pb_slide_content` |
| Blog | `.et_pb_blog_grid` | `.et_pb_post`, `.et_pb_post_content` |
| Contact Form | `.et_pb_contact_form` | `.et_pb_contact_field` |
| Toggle/Accordion | `.et_pb_toggle` | `.et_pb_toggle_title`, `.et_pb_toggle_content` |
| Tabs | `.et_pb_tabs` | `.et_pb_tab`, `.et_pb_tabs_controls` |
| Gallery | `.et_pb_gallery` | `.et_pb_gallery_item` |
| Video | `.et_pb_video` | `.et_pb_video_overlay` |
| Code | `.et_pb_code` | `.et_pb_code_inner` |
| Counter/Bar | `.et_pb_counter` | `.et_pb_counter_container`, `.et_pb_counter_amount` |
| Number Counter | `.et_pb_number_counter` | `.percent` |
| Testimonial | `.et_pb_testimonial` | `.et_pb_testimonial_description` |
| Pricing Table | `.et_pb_pricing` | `.et_pb_pricing_heading`, `.et_pb_pricing_content_top` |
| Divider | `.et_pb_divider` | `.et_pb_divider_internal` |
| Social Media | `.et_pb_social_media_follow` | `.et_pb_social_media_follow_network_link` |
| Search | `.et_pb_search` | `.et_pb_s` (input field) |
| Login | `.et_pb_login` | `.et_pb_login_form` |
| Portfolio | `.et_pb_portfolio` | `.et_pb_portfolio_item` |
| Map | `.et_pb_map` | `.et_pb_map_container` |
| Audio | `.et_pb_audio_module` | `.et_pb_audio_module_content` |
| Sidebar | `.et_pb_widget_area` | Standard WP widget classes |
| Comments | `.et_pb_comments_module` | Standard WP comment classes |
| Countdown | `.et_pb_countdown_timer` | `.et_pb_countdown_timer_container` |

### New Divi 5 Modules

| Module | Purpose |
|--------|---------|
| Group | Container for grouping modules with shared styles |
| Carousel Group | Flexible slider with any module per slide |
| Before/After Image | Interactive image comparison slider |
| Canvas Portal | Off-canvas overlays, side panels, popups |
| Dropdown | Drop-down content with customizable interactions |
| Icon List | Lists with per-item icons and global styles |
| Link | Standalone link element for navigation |
| Lottie | Native Lottie animation integration |
| Timeline (5.6) | Vertical/horizontal event chronologies |
| Breadcrumbs (5.6) | Navigation hierarchy for Theme Builder templates |
| SVG (5.6) | Inline SVG with native stroke/width settings |
| Table of Contents (5.6) | Auto-generated from page headings |
| Instagram Feed (5.6) | Instagram-sourced image gallery |
| Tooltip (5.8) | Native tooltips with full design controls |
| Post Filter / Post Filter Item (5.10) | Front-end Loop Builder filtering |
| Charts (5.11) | Interactive charts, nine formats, tabular data editor |
| Gravity Forms (5.11) | Native Gravity Forms rendering + styling |
| Imagely Gallery (5.11) | NextGEN galleries with Dynamic Assets loading |
| Payment Button (5.11) | PayPal/Stripe payment buttons |
| Slot (5.15) | Instance-specific content area inside a Component (only available inside Components; empty Slots render nothing) |

5.12–5.14 and 5.16–5.21 added no modules; they changed how existing modules emit CSS (presets, Free-Form CSS, LayoutStyle units, preset priority) — see the per-version sections above.

## Divi 5 Design Variable System

Divi 5 has 7 types of Design Variables (managed via the Visual Builder UI):

| Type | Purpose | Example |
|------|---------|---------|
| **Colors** | Brand palette, supports HSL adjustments | Primary brand color |
| **Fonts** | Typography choices | Heading font family |
| **Numbers** | Sizing values (spacing, radius, etc.) | Border radius, padding |
| **Images** | Recurring visual assets | Logo, background |
| **Text** | Repeated text content | Company address |
| **Links** | URL values | Social media links |
| **Gradients** (5.7) | Reusable gradient definitions | Hero background gradient, gradient text fill |

Design Variables complement CSS custom properties — they don't replace them. Use Design Variables for no-code workflows and CSS variables for developer control.

**How Divi emits variables on the frontend** (field-verified on a live 5.20.1 site, 2026-12-20). Divi declares them on `:root` in the `divi-dynamic-critical-inline-css` style block, and module CSS references them with `var()`. They are not resolved to static values:

| Custom property | Source | Safe to reference from your CSS? |
|---|---|---|
| `--gcid-primary-color`, `--gcid-secondary-color`, `--gcid-heading-color`, `--gcid-body-color`, `--gcid-link-color` | Default global colors (Theme Customizer) | Yes — readable names; Divi itself uses `var(--gcid-body-color,#404040)` on `body` |
| `--gcid-<10-char id>` (e.g. `--gcid-7lrtdb031h`) | Custom global colors | Only for one-off site CSS — the ID dies with the variable; never in portable/shipped CSS |
| `--gvid-<id>` + `--et-image-color-weight-gvid-<id>` / `--et-image-blend-gvid-<id>` | Image variables (`url(...)`) | No — internal |
| `--et_global_heading_font`, `--et_global_body_font`, `--et_global_*_font_weight`, `--et_global_body_font_size`, `--et_global_body_font_height` | Global font settings | Yes, for matching Divi typography in custom components |
| `--content-width`, `--content-max-width`, `--section-padding`, `--section-gutter`, `--row-gutter-horizontal`, `--row-gutter-vertical`, `--module-gutter` | Divi layout defaults | Yes, read-only — align custom layouts with Divi's grid instead of hard-coding widths |

Use your own prefixed tokens (`examples/design-tokens.css`) for anything you define. Point them at Divi's readable names when you want builder changes to flow through, e.g. `--my-brand: var(--gcid-primary-color);`.

### Variable Math + Nesting (5.18)
- Type `{{` in a number, text, URL, or CSS number field to insert a variable chip; type operators around it: `Base Space * 2`, `Base Space + Gutter`, `Base Space * -1`.
- Wrap chips in CSS functions directly in the field: `clamp([Heading Min], 7vw, [Heading Max])`, `min([Panel Max], 90vw)`, `max([Panel Min], 50vw)`.
- **Output is native CSS with live `var()` references (field-verified on a live 5.20.1 site, 2026-12-21):**
  - `clamp([Min], 5vw, [Max])` in a heading size field publishes as `font-size:clamp(var(--gvid-…),5vw,var(--gvid-…))`, and `[Min] * 2` publishes as `calc(var(--gvid-…) * 2)`.
  - Number variables are declared on `:root` (`--gvid-<id>: 2rem`).
  - So changing the variable, or its Number mode, updates every expression without regenerating module CSS.
  - In stored content the token is `$variable({"type":"number","value":{"name":"gvid-…","settings":{}}})$`.
- Builder-first rule: a fluid heading or spacing scale that used to need a custom `clamp()` rule per element is now a Number variable plus a field expression. Write CSS only when the value depends on something the builder can't express (container queries, `:has()`, cross-element relationships).

### Variable Groups & Modes (5.20)
- **Modes are defined per variable type, not per group.** Adding a Colors mode gives *every* color variable a value column in that mode, and unset values inherit Global Default. Groups only organize the Variables modal.
- Assign a mode per element (Inherit Parent / Global Default / named mode / Component Default); modes cascade to children.
- 5.20.1 interaction actions **Toggle Mode**, **Add Mode** and **Remove Mode** switch modes on target modules at runtime. This is the builder-native dark-mode toggle.

**Frontend mechanism (field-verified on a live 5.20.1 site, 2026-12-21):**
- An element with a mode gets `data-divi-mode-<type>="vm-<id>"`, for example `data-divi-mode-colors="vm-de31m70vr2"`.
- A `<style id="divi-variable-modes">` block redeclares the variables for each mode:
  ```css
  :root,[data-divi-mode-colors]{ /* defaults */ }
  [data-divi-mode-colors="vm-<id>"]{--gcid-…: <mode value>; …}
  @scope ([data-divi-mode-colors="vm-<id>"]) to ([data-divi-mode-colors]){ :scope,[data-divi-mode-colors]{ … } }
  ```
  Nested assignments therefore win (donut scope), and module CSS keeps using `var(--gcid-…)`.
- This requires browsers that support CSS `@scope`.
- Toggle/Add/Remove Mode interactions only set or remove that attribute on the target element. They write **no cookie or localStorage**, so the state resets on reload.

**Still needs custom code:**
- `prefers-color-scheme` auto-switching and persisting a visitor's choice. Set the same attribute yourself, e.g. `document.body.setAttribute('data-divi-mode-colors', 'vm-<id>')` from `matchMedia` or a cookie. This is the exact mechanism the interaction uses; see `examples/dark-mode.css`.
- Anything bound to hard-coded (non-variable) values.

**Gotcha:** adding the first mode of a type also creates a permanent base mode ("Light Mode" for colors, "Regular" for numbers) that cannot be deleted. From then on Divi emits the `divi-variable-modes` block (about 2 KB inline) on every page, even after you delete your extra modes. Experiment with modes on staging, not production.

### Preset Hierarchy

1. **Option Group Presets** — Modular building blocks for individual properties (e.g., "Primary Button Style")
2. **Element Presets** — Complete design packages for entire module types (e.g., "Hero Section")
3. **Stacked Presets** — Multiple presets layered on one element, merged intelligently
4. **Nested Presets** — Option Group Presets inside Element Presets, individually swappable

Stacked Option Group Presets publish in their authored priority order (fixed in 5.20, including negative priorities), and their Free-Form CSS follows the same order. Element presets no longer override Option Group presets (fixed 5.19.1).

**Recommended workflow:** Define Design Variables → Build Option Group Presets → Nest into Element Presets → Use Inspector to audit consistency.

## Typography Patterns

**Builder-first (5.9+):** variable fonts, drop caps, text-stroke, text columns, text direction, capitalization, and hyphenation are all native builder controls now. Write custom typography CSS only for patterns those controls don't cover.

### Font Stack Template
```css
:root {
  --font-body: 'Fira Sans', system-ui, sans-serif;
  --font-title: 'Josefin Sans', sans-serif;
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-button: 'Lato', Helvetica, Arial, sans-serif;
}
```

### Heading Overrides
```css
body .et_pb_module h1 {
  font-family: var(--font-title) !important;
  text-transform: uppercase;
  letter-spacing: 3px;
}

body .et_pb_module h2 {
  font-family: var(--font-heading) !important;
  color: #3f445e !important;
}
```

### Text Line Length (Readability)
```css
.et_pb_text_inner p,
.et_pb_text_inner li {
  max-width: 60rem;
}

.et_pb_text_align_center .et_pb_text_inner p {
  margin-left: auto;
  margin-right: auto;
}
```

## Responsive Breakpoints

Divi 5 supports 7 customizable breakpoints (3 active by default). The **defaults** — what your media queries must match unless the site owner has customized the widths:

| Divi 5 Name | Default Width | Active by Default | Query Type |
|-------------|---------------|-------------------|------------|
| Phone | 767px | Yes | max-width |
| Phone Wide | 860px | No | max-width |
| Tablet | 980px | Yes | max-width |
| Tablet Wide | 1024px | No | max-width |
| Desktop | BASE | Yes | (no media query) |
| Widescreen | 1280px | No | min-width |
| Ultra Wide | 2560px | No | min-width |

```css
/* BASE: Desktop — no media query */

@media (max-width: 980px) { /* Tablet and below */ }
@media (max-width: 767px) { /* Phone */ }
@media (min-width: 1280px) { /* Widescreen (if enabled) */ }
```

**Enable additional breakpoints in Divi:** Visual Builder → three-dot icon next to device icons → **Sitewide Responsive Breakpoints** → enable Phone Wide, Tablet Wide, Widescreen, Ultra Wide. All widths are customizable there too.

**Optional: 2025-aligned custom widths.** The `responsive-breakpoints-2025.md` reference recommends *customizing* the 7 widths to match 2025 device traffic (479 / 767 / 1023 / 1279 / BASE 1280–1535 / 1536 / 1920). Only write media queries against those values if the site's Divi breakpoints have actually been changed to match — otherwise your CSS and the builder's responsive previews will disagree.

**Best practice:** Use `clamp()`, `vw`, `calc()` for fluid responsive values to reduce breakpoint overrides:
```css
font-size: clamp(1rem, 2vw + 0.5rem, 2rem);
padding: clamp(1rem, 3vw, 4rem);
```

For complete 7-breakpoint templates, device statistics, and typography scales, see:
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/responsive-7-breakpoints.css` — full responsive template
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/references/responsive-breakpoints-2025.md` — 2025 device data, configuration guide, framework comparison

## Layout Patterns

### Flexbox (Default in Divi 5)
```css
.et_pb_row {
  display: flex !important;
  flex-direction: row !important;
  gap: 2rem !important;
  flex-wrap: wrap !important;
}
```

### CSS Grid
**Builder-first (5.9+):** the CSS Grid Editor builds advanced grid layouts visually, including start/end/span offsets and number variables. Reach for it before writing grid CSS. Custom grid CSS is still the right tool for `auto-fit`/`minmax()` intrinsic grids:

```css
/* Free-Form CSS on a row or section */
selector {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}
```

**Flexbox alignment classes (5.11+):** Column, Section, Row, and Group modules emit CSS classes for their flexbox `alignItems` setting — inspect in DevTools before overriding alignment with custom CSS.

## Component Patterns

### Card Pattern
```css
.et_pb_blurb.custom-card,
.et_pb_column.custom-card {
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  transition: all 0.3s ease;
}

.et_pb_blurb.custom-card:hover,
.et_pb_column.custom-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
}
```

### Quote Block Pattern
```css
.et_pb_text.custom-quote {
  border-left: 4px solid #b2a065;
  padding-left: 2rem;
  font-family: var(--font-title);
  font-size: 1.375rem;
  font-style: italic;
}
```

### Info Box Pattern
```css
.custom-info-box {
  background-color: #f5f5f5;
  border-left: 4px solid #b2a065;
  padding: 2rem;
  border-radius: 0 8px 8px 0;
}
```

## Design Token Template

```css
:root {
  /* Brand Colors */
  --color-primary: #2ea3f2;
  --color-primary-hover: #1a8fd4;
  --color-secondary: #b2a065;
  --color-secondary-hover: #9a8a57;

  /* Dark Theme */
  --color-dark-section: #1d1f22;
  --color-dark-overlay: rgba(29, 31, 34, 0.95);
  --color-gray-section: rgba(150, 150, 150, 0.47);

  /* Text Colors */
  --color-white: #ffffff;
  --color-body-text: #222222;
  --color-body-text-light: #666666;
  --color-heading-text: #333333;
  --color-heading-accent: #3f445e;

  /* Backgrounds */
  --color-light-gray: #f5f5f5;
  --color-footer: #1d1f22;

  /* Typography */
  --font-body: 'Fira Sans', system-ui, sans-serif;
  --font-title: 'Josefin Sans', sans-serif;
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-button: 'Lato', Helvetica, Arial, sans-serif;

  /* Sizing */
  --max-width: 1400px;
  --max-width-text: 60rem;
  --radius-card: 8px;
}
```

## Performance Best Practices

1. **Enable Dynamic CSS** — 94% smaller stylesheets
2. **Enable Critical CSS** — eliminates render-blocking requests
3. **Disable Static CSS during development** — enable after finalization
4. **Don't combine Divi Critical CSS with WP Rocket RUCSS** — they conflict
5. **Use `clamp()` and fluid values** to reduce breakpoint-specific CSS

## Accessibility Patterns

1. **Use Semantic Elements** to change `<div>` to `<nav>`, `<section>`, `<header>`, etc.
2. **Add ARIA attributes** via Attributes panel or accessibility plugins
3. **Visible focus indicators** for keyboard navigation
4. **Color contrast** — meet WCAG 2.1 AA standards
5. **Recommended plugin:** Divi-Modules Accessibility Attributes

## Composable Settings (Divi 5.2+)

Composable Settings let you enable **any** of Divi's design options for **any** module sub-element. This dramatically reduces the need for custom CSS.

### What It Replaces
Before 5.2, adding a width to a button, a border to a title, or an animation to an image required custom CSS. Now you can toggle these on in the builder.

### How It Works
1. Select any module sub-element (Title, Body, Button, Image, etc.)
2. Click the **Compose Settings** icon
3. Enable any design option: sizing, spacing, borders, animations, transforms, etc.
4. Configure directly in the builder UI

### When to Still Use CSS
- Complex selectors or pseudo-elements
- Design patterns not covered by builder options
- Cross-element relationships (sibling/parent selectors)
- `@media` queries beyond Divi's breakpoint system
- `prefers-reduced-motion` and other preference queries
- Custom animations with `@keyframes`

## Canvas System (Divi 5+)

### Canvas Types
- **Main Canvas** — the page's primary visible content
- **Local Canvases** — detached workspaces per page/template, kept separate until connected
- **Global Canvases** — site-wide reusable canvases (e.g., shared popup, menu)

### CSS Patterns for Canvas Content
```css
/* Off-canvas menu styling */
.{prefix}-offcanvas {
  position: fixed;
  top: 0;
  left: -100%;
  width: min(80vw, 400px);
  height: 100vh;
  z-index: var(--z-fixed, 1030);
  transition: left 0.4s cubic-bezier(0.22, 1, 0.36, 1);
  overflow-y: auto;
}

/* Popup/modal overlay */
.{prefix}-modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
  backdrop-filter: blur(4px);
  z-index: var(--z-modal, 1050);
}
```

### Interaction Builder + Canvas Workflow
1. Build content in a local or global canvas
2. Use Canvas Portal Module to inject at a specific layout location
3. Create Interactions on main canvas targeting canvas elements
4. Triggers: Click, Mouse Enter/Exit, Viewport Enter/Exit, Load
5. Divi auto-appends targeted canvases to the main canvas on the frontend

## Loop Builder

Build dynamic content layouts without plugins:
1. Design the loop item template using Divi modules
2. Divi pulls and repeats data from the database
3. Combine with CSS Grid for product grids, blog layouts, etc.
4. Add front-end filtering with the Post Filter + Post Filter Item modules (5.10+) — filter state is carried in bookmarkable URL parameters, no custom JS needed

```css
/* Loop Builder grid layout */
selector {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: clamp(1rem, 2vw, 2rem);
}
```

## Best Practices Summary

1. **Check Composable Settings first** — many CSS overrides are now unnecessary in Divi 5.2+
2. **Use pseudo-class editing in the builder (5.3+)** — `:checked`, `:focus`, `:active` no longer need custom CSS for most use cases
3. **Set Aspect Ratio on every image (5.5+)** — eliminates CLS with zero custom CSS
4. **Use the Sizing Variable Generator (5.4+)** instead of hand-writing clamp() for fluid type scales
5. **Use Gradient Variables (5.7+)** instead of repeating `linear-gradient()` values, and builder text effects instead of `background-clip: text` CSS
6. **Use the CSS Grid Editor (5.9+)** for explicit grid layouts; reserve custom grid CSS for `auto-fit`/`minmax()` intrinsic grids
7. **Use builder typography controls (5.9+)** for variable fonts, drop caps, text columns, and hyphenation
   - and **Design > Filters (5.12+)** for backdrop blur / invert / sepia instead of `backdrop-filter` / `filter` custom CSS
   - and **Variable Math (5.18+)** — `clamp()` / `calc()` with Number variables directly in builder fields — instead of per-element fluid CSS
   - and **Variable Modes + Toggle Mode interactions (5.20+)** for light/dark theming instead of class-toggle CSS + JS
8. **Use Free-Form CSS** with `selector` keyword for per-element styling
9. **Use `body` prefix and `!important`** when overriding Divi buttons and module styles
10. **Prefix all custom classes** to avoid conflicts (e.g., `my-btn`)
11. **Use CSS Variables in `:root`** for maintainability
12. **Use Design Variables + Nested Presets (5.3+)** for no-code consistency
13. **Use Custom HTML Wrappers** instead of Code Modules for structural needs
14. **Use Canvases** for off-canvas menus, popups, and staging areas
15. **Test all active breakpoints** before production
16. **Use `clamp()` for fluid responsive values** to minimize breakpoint overrides
17. **Avoid numbered classes** (`.et_pb_text_0`) — use custom classes (doubly so inside Components, 5.15+, where one instance's order class is not a stable handle)
18. **Clear Static CSS cache** after any style changes
19. **Include `prefers-reduced-motion`** with all animations
20. **Add `:focus-visible` styles** — Divi removes default focus indicators

## Reference Files

For complete examples, see:
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/button-variants.css` — Button style variants
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/design-tokens.css` — Design system tokens template
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/animations.css` — Animation patterns with reduced-motion
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/dark-mode.css` — System-aware dark mode
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/woocommerce.css` — WooCommerce styling patterns
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/accessibility.css` — WCAG 2.1 AA accessibility fixes
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/responsive-7-breakpoints.css` — Full 7-breakpoint responsive template (2025)
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/loop-builder.css` — Loop Builder CSS Grid patterns, masonry, product cards, pagination
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/forms.css` — Form styling with Divi 5.3 pseudo-class editing, Contact Form 7
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/examples/new-modules.css` — Styling for the 5.6–5.11 new modules (Timeline, Breadcrumbs, SVG, TOC, Instagram Feed, Tooltip, Post Filter, Charts, Gravity Forms, Payment Button)
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/references/divi-selectors.md` — Complete selector reference
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-css-patterns/references/responsive-breakpoints-2025.md` — 2025 breakpoint research and device statistics
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-compatibility/references/unit-conversions.md` — CSS unit reference (in the compatibility skill)
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-performance/SKILL.md` — Performance optimization patterns (Critical CSS, Dynamic CSS, font loading)
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-performance/references/core-web-vitals.md` — Full Core Web Vitals reference
