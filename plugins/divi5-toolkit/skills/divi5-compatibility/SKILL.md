---
name: Divi 5 Compatibility
description: Use this skill when validating CSS for Divi 5 / Divi 5.21 compatibility, checking unsupported features or units, troubleshooting Divi CSS that isn't applying, debugging plugin conflicts (WP Rocket, LiteSpeed, Wordfence, WooCommerce, Perfmatters), migrating from Divi 4 to Divi 5, understanding breakpoints, applying the 5.5 Aspect Ratio + Framing settings to prevent CLS, using the 5.3 pseudo-class editing modes (:checked / :focus / :active) instead of custom CSS, the 5.4 Sizing Variable Generator and Relative Colorscheme Generator, the 5.7 Gradient Variables and text effects, the 5.9 Variable Fonts and CSS Grid Editor, the 5.12 backdrop-blur / invert / sepia Filters and AI Agents, the 5.13 LayoutStyle unit coverage, preset-class and migrated Free-Form CSS fixes, the 5.15 Components + Slot module (global modules converted to Components, detached settings now inherit), the 5.18 preset-ID omission and Variable Math, the 5.20 stacked-preset priority fix and Variable Groups & Modes, the newer modules (Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed, Tooltip, Post Filter, Charts, Gravity Forms, Payment Button, Imagely Gallery), Nested Option Presets, Critical CSS / Dynamic CSS / Inline Stylesheets, recovering missing or deleted Divi 5 page content (WordPress Revisions vs the builder History panel), or fixing "styles not working" / "button override not working" / "static CSS cache" issues. Provides compatibility rules, validation patterns, specificity fixes, composable settings alternatives, version-specific bug fix history, and a full error-message reference.
user-invocable: false
---

# Divi 5 Compatibility Reference

**Divi 5 Version:** 5.21.0 (December 22, 2026 — Divi 5.0 released February 26, 2026; weekly-to-biweekly release cadence)
**Architecture:** React 18, no Shadow DOM, standard DOM with `et_pb_*` classes
**Key recent additions:**
- 5.2 — Composable Settings (toggle any design option on any sub-element)
- 5.3 — Pseudo-class editing (`:checked`, `:focus`, `:active`), Contact Form 7 Styler, Nested Option Presets
- 5.4 — Sizing Variable Generator, Relative Colorscheme Generator
- 5.5 — Aspect Ratio + Framing on all images, Image Presets, SVG sanitization
- 5.6 — Five new modules (Timeline, Breadcrumbs, SVG, Table of Contents, Instagram Feed), Color Scale + Color Harmony Generators
- 5.7 — Gradient picker overhaul, Gradient Variables (7th Design Variable type), gradient/image text fills, text-stroke
- 5.8 — Customizable Workspaces, Tooltip module
- 5.9 — Variable Fonts + new typography controls (drop caps, text columns, hyphenation), visual CSS Grid Editor
- 5.10 — Post Filter + Post Filter Item modules (front-end Loop Builder filtering), corrected fluid breakpoint sizing, row-granular lazy loading
- 5.11 — Charts, Gravity Forms, Imagely Gallery, Payment Button modules; flexbox `alignItems` CSS classes on Column/Section/Row/Group
- 5.12 — AI Agents (natural-language builder automation), backdrop blur / invert / sepia Filters, module presets now emit CSS classes + attributes on the frontend wrapper, WordPress 7.1 block-editor compatibility
- 5.13 — Maintenance release: expanded LayoutStyle unit coverage (display, gaps, flex), migrated Divi 4 Free-Form CSS now applies on the frontend, Contact Form **Show Labels** option, Slider swipe-controls bar, four security fixes. 5.13.1 refreshed Divi AI models
- 5.14 — Declared production-ready; Show Labels on Email Optin + Comments; Column Module Elements CSS beats phone gutter/stacked-width rules; Theme Options CSS no longer loads in the builder's top window
- 5.15 — **Components + Slots**: global modules became Components (auto-converted), new **Slot** module, selective sync ("Make Editable on Instances"), nested components, Components Manager
- 5.16 — Multi-select + bulk editing; Menu **Collapsible Mobile Menu** for nested submenus
- 5.17 — **Icon Manager** (custom SVG / icon-font collections); native icons ship as WOFF2
- 5.18 — Variable Math, nested variables, variables inside `calc()`/`clamp()`/`min()`/`max()`; presets stop emitting CSS IDs / `id` attributes (duplicate-ID fix). 5.18.1/5.18.2 point fixes
- 5.19 — Divi Notes (builder-only); MultiView/Waypoints scripts no longer loaded needlessly. 5.19.1 added **Static** positioning and stopped rendering instances of deleted components
- 5.20 — **Variable Groups & Modes**; stacked Option Group Presets publish in authored priority order; global variables cached; WP block styles dropped on Divi-only pages; layout-import CSS sanitization fix. 5.20.1 (December 5) added **Toggle / Add / Remove Mode** interaction actions
- 5.21 — Container query units in width settings and Global Number Variables; `svh` / `lvh` / `dvh` in sizing controls; Accordions can start closed; shared CSS cache across eligible posts; custom CSS on disabled breakpoints no longer applies
- **Official Divi MCP server:** shipped, free, announced December 23, 2026 (per the announcement, not field-verified). Needs WordPress 6.9+, an administrator account, HTTPS (local sites exempt) and application passwords; enabled at Divi > Divi MCP

## CSS Feature Support

### Unit Picker Dropdown (Builder Fields)

| Unit | Status | Notes |
|------|--------|-------|
| `px` | Supported | Standard absolute unit |
| `%` | Supported | Percentage |
| `em` | Supported | Relative to parent font |
| `rem` | Supported | Relative to root font |
| `vw` | Supported | Viewport width |
| `vh` | Supported | Viewport height |
| `in`, `mm`, `cm`, `pt`, `pc` | Supported | Print/absolute units |

### Advanced Units (Freeform/Advanced Input Mode)

All valid CSS units work in advanced input mode and in custom CSS fields:

| Unit | Status | Notes |
|------|--------|-------|
| `ch` | Works in custom CSS | Not in dropdown; works in freeform/advanced/child theme |
| `ex` | Works in custom CSS | Not in dropdown; works in freeform/advanced/child theme |
| `dvh`, `svh`, `lvh` | Supported in sizing controls (5.21+) | Dynamic/small/large viewport-height units; custom CSS on any version |
| `cqw` and other container query units | Supported in width settings and Global Number Variables (5.21+) | Custom CSS on any version |
| `vmin`, `vmax` | Works in custom CSS | Viewport min/max |

**Key insight:** Since Divi 5 renders standard HTML without Shadow DOM, any CSS feature the browser supports will work in custom CSS, Code Modules, Free-Form CSS, or child theme stylesheets. The unit picker dropdown is limited, but custom CSS is not.

### CSS Functions

| Function | Status | Notes |
|----------|--------|-------|
| `calc()` | Fully supported | Works in builder fields and custom CSS |
| `clamp()` | Fully supported | Great for fluid responsive values |
| `min()` | Fully supported | Works in builder fields |
| `max()` | Fully supported | Works in builder fields |
| `var()` | Fully supported | CSS custom properties |

### Modern CSS Features (via Custom CSS)

| Feature | Status | Notes |
|---------|--------|-------|
| CSS Variables | Supported | Must be in `:root` for global scope |
| Flexbox | Native | First-class builder support |
| CSS Grid | Native | Convertible from flexbox in builder |
| Container queries (`@container`) | Works | Via custom CSS/child theme (not in builder UI) |
| `:has()` selector | Works | Via custom CSS/child theme |
| CSS nesting | Works | Browser-native feature, via custom CSS |
| Cascade layers (`@layer`) | Works | Via custom CSS/child theme |
| `@media` queries | Works | Standard responsive tool |

### CSS Keywords

`auto`, `none`, `unset`, `inherit`, `fit-content` — all supported in advanced unit fields.

## Validation Rules

### Rule 1: Button Specificity (Critical)
```css
/* WILL NOT WORK — Divi overrides this */
.et_pb_button {
  background-color: #000000;
}

/* WILL WORK — proper override */
body .et_pb_button {
  background-color: #000000 !important;
}
```

**Required for buttons:**
- `body` prefix for specificity
- `!important` on all properties

### Rule 2: CSS Variable Scope
```css
/* May not work globally — wrong scope */
.my-section {
  --my-color: #2ea3f2;
}

/* WILL WORK — :root scope */
:root {
  --my-color: #2ea3f2;
}
```

### Rule 3: Code Module Wrapping
```html
<!-- INVALID — raw CSS in Code Module -->
.my-class { color: red; }

<!-- VALID — wrapped in style tags -->
<style>
.my-class { color: red; }
</style>
```

### Rule 4: Theme Options Format
Theme Options Custom CSS must NOT have `<style>` tags.

### Rule 5: Module Advanced Tab CSS Fields
The Module Element CSS fields (Title, Body, Button, Main Element, Before, After) accept **property declarations only** — no selectors or braces. Use Free-Form CSS for full rulesets.

```css
/* Module Element field (properties only): */
color: red;
font-size: 1.2rem;

/* Free-Form CSS (full rulesets with selector keyword): */
selector h4 { color: red; line-height: 1.5; }
selector:hover { transform: scale(1.02); }
```

### Rule 6: Numbered Classes Are Fragile
```css
/* FRAGILE — changes when modules are reordered */
.et_pb_text_0 { color: red; }

/* STABLE — use custom classes instead */
.my-intro-text { color: red; }
```

## Responsive Breakpoints

Divi 5 ships with 7 breakpoints, but **only 3 are active by default**:

| Breakpoint | Default Width | Active by Default | Query Type |
|------------|---------------|-------------------|------------|
| Phone | 767px | Yes | max-width |
| Phone Wide | 860px | No (enable in builder) | max-width |
| Tablet | 980px | Yes | max-width |
| Tablet Wide | 1024px | No (enable in builder) | max-width |
| Desktop | (base) | Yes (cannot be disabled) | N/A |
| Widescreen | 1280px | No (enable in builder) | min-width |
| Ultra Wide | 2560px | No (enable in builder) | min-width |

All breakpoint widths are customizable. Custom breakpoints configured via Sitewide Responsive Breakpoints modal in the Visual Builder.

Do not assume 980/767 when writing media queries against Divi's flex columns; read the page's own CSS. Field-verified on a live 5.21.0 site, 2026-12-23: a four-column row (`et_flex_column_6_24 et_flex_column_12_24_tablet et_flex_column_24_24_phone`) switches at 862px, and the page CSS uses `@media only screen and (max-width:861px)` and `(max-width:479px)`.

### Standard Media Queries
```css
/* Phone (default active) */
@media (max-width: 767px) { }

/* Tablet (default active) */
@media (max-width: 980px) { }

/* Widescreen (must enable) */
@media (min-width: 1280px) { }

/* Ultra Wide (must enable) */
@media (min-width: 2560px) { }
```

**Note:** The visibility toggle only supports the original 3 breakpoints (desktop, tablet, phone). Use CSS for visibility on custom breakpoints.

## Common Issues & Fixes

### Issue: Button styles not applying
**Symptom:** Custom button colors/styles ignored
**Cause:** Low specificity, missing !important
**Fix:**
```css
body .et_pb_button {
  background-color: #000000 !important;
  border-radius: 0 !important;
  /* ALL properties need !important */
}
```

### Issue: Custom CSS overridden by Divi
**Symptom:** Styles appear struck-through in DevTools
**Cause:** Divi's `cached-inline-styles` CSS loads after child theme stylesheets
**Fix:** Move CSS to Theme Options Custom CSS panel (loads later in cascade), increase selector specificity, or use `!important`.

### Issue: CSS Variables not working
**Symptom:** Variables undefined or not applying
**Cause:** Wrong scope or Divi 5.1 unit picker bug (fixed)
**Fix:**
```css
:root {
  --my-color: #2ea3f2;
}
.element {
  color: var(--my-color);
}
```

### Issue: Visual Builder vs Frontend differences
**Symptom:** Styles look different in builder vs live site
**Cause:** Builder renders in an iframe with different CSS context
**Fix:** Always test on the frontend. Use Safe Mode (Divi > Support Center) to isolate.

### Issue: Styles lost after Divi update
**Symptom:** Custom CSS disappears or breaks after updating
**Cause:** Static CSS cache is stale
**Fix:** Clear at Divi > Theme Options > Builder > Advanced > Static CSS File Generation > Clear. Disable Static CSS during active development.

### Issue: Font not loading
**Symptom:** Fallback font displays instead
**Cause:** Websafe fonts incorrectly generating Google Fonts API requests (fixed in 5.1)
**Fix:** Ensure font is loaded via Google Fonts or @font-face. Use exact name with fallbacks:
```css
font-family: 'Fira Sans', system-ui, sans-serif !important;
```

### Issue: Layout breaking on mobile
**Symptom:** Elements stack or overflow incorrectly
**Cause:** Divi 5 uses Flexbox by default; custom CSS may conflict
**Fix:** Work with Divi's Flexbox controls in the builder, or override completely:
```css
.et_pb_row {
  display: flex !important;
  flex-direction: row !important;
  gap: 2rem !important;
}
```

### Issue: Hover states not working
**Symptom:** Hover effects ignored
**Cause:** Divi's inline styles override
**Fix:**
```css
body .et_pb_button:hover {
  background-color: #222222 !important;
}
```

### Issue: A Button changes width on hover after custom padding (5.21+, field-verified on a live 5.21.0 site, 2026-12-23)
**Symptom:** A Button module with icons switched off has a custom side padding, and it resizes under the pointer.
**Cause:** 5.21 prints `#page-container :where(body #page-container .et_pb_section .et_pb_button_N:hover){padding-right:1em!important;padding-left:1em!important}`. `:where()` adds nothing, so its specificity is (1,0,0), and it is `!important`; `body .et_pb_button:hover` loses to it.
**Fix:** Put `#page-container` in the selector and `!important` on the padding. A separate `:hover` selector is not needed: the rule below is (1,2,0) and still matches while the button is hovered, so it beats Divi's (1,0,0) there too (field-verified 2026-12-24: the same width at rest and on hover without any `:hover` selector):
```css
#page-container .my-btn.et_pb_button {
  padding-left: 2em !important;
  padding-right: 2em !important;
}
```
If you do write `:hover` selectors and restyle the same button in more than one media-query block, repeat them in every block: a `:hover` selector in one block outranks a plain selector in another, and the button then changes size under the pointer for a reason that has nothing to do with Divi.

### Issue: A search results page has none of the custom CSS (field-verified on 5.20.1 and a live 5.21.0 site, 2026-12-23)
**Symptom:** Theme Options Custom CSS / Additional CSS works on pages, posts and category archives but not on search results.
**Cause:** The search results page loads `et-cache/global/et-divi-customizer-tb-….min.css`, which is the customizer CSS **without** the custom CSS store (about 20 KB against 44 KB on the measured site). Divi builds that file this way; it is not a stale cache, and 5.21.0 did not change it.
**Fix:** From a small site plugin, print `wp_get_custom_css_post()->post_content` in a `<style>` at the end of the head on `is_search()`. Before debugging selectors, look for one of your custom properties or classes in what the page actually loads.

### Issue: CSS on a disabled breakpoint stopped applying (5.21+)
**Symptom:** After updating to 5.21, custom CSS that had been taking effect disappears from the builder and the front end.
**Cause:** The CSS is assigned to a disabled breakpoint. Before 5.21 it applied anyway; 5.21 fixed that.
**Fix:** Enable the breakpoint, or move the CSS to an active one.

### Issue: The class I set on a module is missing on the frontend (pre-5.12)
**Symptom:** You add `my-card` under Advanced > Attributes > class, but the frontend wrapper only carries the class from the module's Element/Attributes **preset**, so `.et_pb_blurb.my-card` matches nothing.
**Cause:** Before Divi 5.12 a CSS class defined in a preset overrode the local module class instead of merging with it. Separately, presets that defined interactions, main-wrapper attributes, or CSS classes did not emit them at all.
**Fix:** Update to Divi 5.12+ (both fixed). On older versions, move the class from the preset to the module (or vice versa) so only one source sets it, then clear Static CSS.

### Issue: Free-Form CSS migrated from Divi 4 works in the builder but not on the frontend (pre-5.13)
**Symptom:** After a Divi 4 → 5 migration, a module's Free-Form CSS (using `selector`) renders correctly inside the Visual Builder but is absent from the frontend stylesheet.
**Cause:** Migrated free-form custom CSS was not emitted on the frontend. Fixed in Divi 5.13 so the frontend matches the builder.
**Fix:** Update to Divi 5.13+ and clear Static CSS. If you can't update, copy the rule into Theme Options Custom CSS with an explicit class selector as a temporary bridge, then remove it after updating.

### Issue: Theme Builder header/footer background bleeds into page content (pre-5.13)
**Symptom:** A background set on the Theme Builder header or footer *content area* also paints behind native page content.
**Cause:** Content-area backgrounds in TB header/footer layouts leaked into the page body. Fixed in 5.13.
**Fix:** Update to 5.13+. Workaround on older versions: move the background from the layout's content area to the section inside the header/footer template.

### Issue: A global module looks different after updating to 5.15+
**Symptom:** After the 5.15 update, an instance of a former global module shows the shared design where it used to show nothing (e.g., an unsynced background or font now matches the original).
**Cause:** 5.15 converted global modules to Components. Before 5.15, unsyncing a setting left it **empty**; now a detached setting **inherits the component's value** until you override it.
**Fix:** Open the instance and set an explicit local value on the setting (it is already "Editable on Instances"). Don't add CSS to blank it out — the local value survives regenerations, CSS doesn't track per-instance state.

### Issue: Custom CSS on one component instance changes every instance (5.15+)
**Symptom:** Free-Form or Module Elements CSS added to a module inside a Component appears on every page that uses the Component.
**Cause:** Every setting in a Component — including its CSS — is shared by default.
**Fix:** Either make that setting editable per instance (hover the label → link icon → **Make Editable on Instances**), or put a per-instance class in an editable Attributes field and scope a Theme Options / child-theme rule to that class. Instances render with no component wrapper or class, and each gets its own order class (`.et_pb_row_2`, `.et_pb_row_3` — field-verified 5.20.1), but those renumber on any page edit, so don't use them as the handle.

### Issue: Selector for a preset-defined CSS ID matches nothing (5.18+)
**Symptom:** `#hero-cta` was set in a module preset; the rule worked on 5.13–5.17 and stopped matching after updating.
**Cause:** 5.13 started emitting preset CSS IDs; 5.18 deliberately omits preset CSS IDs and `id` custom attributes (a preset applied to two modules produced duplicate DOM IDs). Presets still emit classes, interactions, and wrapper attributes.
**Fix:** Set the ID on the module itself (Advanced > Attributes), or — better — target a class from the preset.

### Issue: Preset cascade order changed after updating to 5.20
**Symptom:** With several Option Group Presets stacked on one element, a different preset's value (or Free-Form CSS) now wins.
**Cause:** Before 5.20, published CSS for stacked Option Group Presets could ignore the authored priority (especially negative priority values). 5.20 publishes in authored order.
**Fix:** Reorder the stacked presets so the intended one has priority, then remove any `!important` or specificity hacks added to fight the old order.

### Issue: Theme Options Custom CSS no longer styles the Visual Builder interface (5.14+)
**Symptom:** CSS in Theme Options that adjusted the builder chrome (panels, toolbar) stopped applying after 5.14.
**Cause:** By design — Theme Options Custom CSS no longer loads in the builder's top window, only in the page canvas.
**Fix:** Nothing to fix for page styling. For builder-UI customization use Workspaces (5.8+) or a small admin-only stylesheet enqueued by the child theme.

### Issue: Colors don't switch when a Variable Mode changes (5.20+)
**Symptom:** A section set to a dark mode (or toggled by a Toggle Mode interaction) switches some colors but not others.
**Cause:** Only values bound to variables in the moded group follow the mode. Hard-coded hex values — in builder fields or in custom CSS — don't.
**Fix:** Replace the fixed value with the variable (right-click → Convert to Variable). Custom CSS follows modes automatically if it uses `var(--gcid-…)` — Divi redeclares those properties under `[data-divi-mode-colors="vm-<id>"]` (field-verified 5.20.1).

### Issue: Dark-mode toggle resets on reload (5.20.1+)
**Symptom:** A Toggle Mode interaction switches a section or the page to a dark mode, but the next page load is light again.
**Cause:** Mode interactions only add/remove the `data-divi-mode-<type>="vm-<id>"` attribute on the target element; they write no cookie or localStorage (field-verified 5.20.1).
**Fix:** For persistence or `prefers-color-scheme` detection, set the same attribute with a small script (see the "Divi 5.20+ bridge" in `css-patterns/examples/dark-mode.css`).

### Issue: A `divi-variable-modes` style block appears on every page after experimenting with modes (5.20+)
**Symptom:** After adding and then deleting a Variable Mode, every page still ships an inline `<style id="divi-variable-modes">` block.
**Cause:** Adding the first mode of a type creates a base mode ("Light Mode" / "Regular") that the builder will not delete. Its existence keeps the modes stylesheet on, even with no assignments.
**Fix:** Harmless visually (it repeats the default values), about 2 KB per page. There is no builder control to remove the base mode; test modes on staging.

### Issue: Header/menu layout breaks after clearing Static CSS (5.6, field-verified 2026-06-12)
**Symptom:** A previously centered header menu (e.g., `inline_centered_logo` style) packs to the left on every page immediately after clearing the Static CSS cache. No custom CSS touches the menu.
**Cause:** Regeneration re-emits the template's flex layout CSS using current defaults (`justify-content: start`). Modules configured before Divi exposed explicit Flex options (or left at "default") inherited centering implicitly; the regenerated CSS doesn't reproduce it. Diagnostic signature: `.et_pb_menu_inner_container` computes `justify-content: start` and `.et_pb_menu__wrap` computes `flex: 0 1 auto` while the stylesheet still contains `flex: 1 1 auto` for it.
**Fix:** In the Theme Builder, set the menu module's **Justify Content** and **Align Items** explicitly — per breakpoint (e.g., Desktop: Center; Tablet/Phone: Space Between so the logo stays left and the hamburger stays right). Any setting change + Save forces a clean regeneration. Do NOT patch with custom CSS first — the builder-native fix survives future regenerations.

### Issue: Custom CSS targeting `et_pb_section_N_tb_header` / `_tb_footer` silently stops matching (field-verified 2026-06-12)
**Symptom:** A rule scoped to a numbered Theme Builder template class (e.g., `.et_pb_section_1_tb_footer`) stops applying after editing/resaving any template — no error, the selector just matches nothing.
**Cause:** Resaving a Theme Builder template can renumber its `et_pb_section_N_tb_*` classes (e.g., `_1_` → `_3_`). Numbered **template** classes are exactly as fragile as page-level numbered selectors (`.et_pb_text_0`), but they look stable because they survive page edits — they only break on template saves, which makes the failure hard to trace.
**Fix:** Scope to the stable Theme Builder layout wrappers instead: `.et-l--header`, `.et-l--body`, `.et-l--footer` (e.g., `.et-l--footer a[href^="tel:"]`). Treat `et_pb_*_N_tb_*` in custom CSS as a P0 finding, same as any numbered selector.

### Issue: Page content or layout disappeared — how to recover it (verified 2026-09-28)
**Symptom:** Sections vanish after Publish/Update, a section/row was deleted by mistake, or a page comes back blank after migration. The builder's History panel is empty or the tab was already closed.
**Where the data actually lives:** Divi 5 stores the page layout in `post_content` as block markup (`<!-- wp:divi/section {...} -->` … `<!-- /wp:divi/section -->`). The Divi 5 Migrator rewrites Divi 4 shortcodes into this format in place ("the conversion occurs at the database level"). Postmeta holds only flags such as `_et_pb_use_builder`, not the layout. WordPress Revisions snapshot `post_content`, so any revision saved before the mistake contains the full layout — Elegant Themes' own Divi 5 recovery guide lists Revisions as the first method. **Do not** tell users Revisions can't recover Divi 5 content.
**Exception:** Theme Builder header/body/footer layouts are separate posts (`et_header_layout`, `et_body_layout`, `et_footer_layout`, grouped under an `et_template`). A page's revisions never contain template edits, and a template's revisions never contain page edits.
**Fix (in order):**
1. **WordPress Revisions** — Pages → All Pages → Edit → *Revisions* (right sidebar) → step back through the timeline → *Restore This Revision*. Verify before restoring: `wp post list --post_type=revision --post_parent=<ID> --fields=ID,post_modified`, then `wp post get <REV_ID> --field=post_content | grep -c 'wp:divi/'` (a count above 0 means the layout is in that revision). Via REST with edit-capable auth: `/wp/v2/pages/<ID>/revisions?context=edit` and compare `content.raw`. If no useful revision exists, check `WP_POST_REVISIONS` in `wp-config.php` — `false` or a low cap silently discards history.
2. **Divi History panel** (gear icon → History) — works only while the original browser tab is still open; it resets on reload or close. Not an after-the-fact recovery path.
3. **Theme Builder templates** — use the Theme Builder's own History (same session-only limit) or re-import the last portability JSON export. Page revisions won't help here.
4. **Hosting backup** — last resort; everything after the backup date is lost.
**Prevention:** Export the page or template (portability JSON) before destructive edits, keep `WP_POST_REVISIONS` enabled, and set the builder's History State Interval to "after every action".

## Plugin Conflict Reference

### Cache Plugins
- **WP Rocket + RUCSS**: Divi auto-disables Dynamic CSS when RUCSS is active. Use CSS Safelist to preserve Divi selectors.
- **Host page caches (Cloudways, Kinsta, etc.)**: Pre-5.12 Divi purged the *entire* third-party page cache on every page save or Visual Builder open. Fixed in 5.12 — update if editors complain about site-wide slowdowns after each save.
- **LiteSpeed Cache**: May show unstyled HTML initially. Whitelist `admin-ajax.php` in ModSecurity. (Pre-5.8 Divi caused LiteSpeed to purge entire entry sets on every edit — fixed in Divi 5.8.)
- **Autoptimize**: jQuery deferral can cause fatal errors with Divi.
- **General rule:** Disable Divi performance options (Static CSS, Dynamic CSS, JS deferral) during development. Enable after finalization.

### Security Plugins
- **Wordfence**: Firewall can block page saves. Use Learning Mode during Divi updates.
- **Multiple security plugins**: Use only one — they conflict with each other.

### WooCommerce
- Cart/checkout pages may lose formatting after updates.
- Product **bulk edit** timing out (pre-5.12): Divi cleared its CSS cache on every product save. Fixed in 5.12.
- Variation image switching in Theme Builder responsive layouts (fixed 5.12); Woo Products modules blank when editing shop/archive templates in the frontend Theme Builder (fixed 5.13).
- 5.14–5.20: first-time Product/Cart/Checkout templates use Divi 5 Flex defaults (5.14); guest checkout creating an account when unchecked (5.14); Loop Builder Add To Cart honors the archive AJAX setting (5.15.1); Shop page built with Divi showing blank, sale badges over mobile header dropdowns (5.18.1); loop prices follow tax display settings (5.19.1); featured/sale filters on product loops, Woo Cart Products Update button styles (5.20); Woo Product Tabs rendering empty (5.20.1).
- **Fix:** Disable Dynamic CSS in Divi Theme Options > Performance. Divi 5 offers native Woo Cart and Checkout modules.

## Divi 4 to Divi 5 Migration

### What Changes
- Shortcodes (`[et_pb_section]`) → JSON block format
- HTML structure changes — CSS selectors may break
- CSS ID & Classes field → Attributes panel (Advanced tab)
- Custom JS targeting Divi 4 DOM may fail
- Divi 5 global modules became **Components** in 5.15 (automatic; detached settings now inherit the component's value instead of rendering empty)
- Third-party D4 modules load in backward-compatibility mode (full D4 framework)

### Migration Checklist
1. Back up the full site (database + files)
2. Test on staging environment first
3. Inspect new HTML structure in browser DevTools
4. Adapt custom CSS selectors for new class structure
5. Move CSS IDs/classes to new Attributes panel
6. Test all custom JavaScript hooks
7. Clear Static CSS cache after migration
8. Check third-party plugin compatibility tags

### Backward Compatibility
- D4 modules auto-detected and loaded with D4 framework
- If a page has even one D4 module, the **entire page** loads D4 framework (performance hit)
- Legacy modules trigger AJAX reload when editing in Visual Builder

## Debugging Techniques

### Browser DevTools
1. **Computed tab:** Shows final applied values — identifies which style "won"
2. **Styles tab:** Shows cascaded styles with source locations. Struck-through = overridden.
3. **In Visual Builder:** Right-click is disabled. Hover over the admin bar to right-click and inspect.

### Divi Safe Mode
- **Location:** Divi > Support Center > Safe Mode
- Disables third-party plugins, child themes, and custom code for your session only
- If the problem disappears, it's caused by a plugin/child theme/custom code

### Static CSS Troubleshooting
- Clear: Divi > Theme Options > Builder > Advanced > Static CSS > Clear
- Keep disabled during development
- Per-page setting defaults to TRUE even if globally disabled

### D5 Dev Tool
- [github.com/elegantthemes/d5-dev-tool](https://github.com/elegantthemes/d5-dev-tool) — debugging modal for the Visual Builder

## Composable Settings Compatibility (Divi 5.2+ through 5.20)

Composable Settings let you enable any design option for any module sub-element directly in the builder. Before reaching for custom CSS, check if the styling can be achieved natively:

| CSS Pattern | Composable Alternative | Since |
|-------------|----------------------|-------|
| Width/height on buttons | Enable Sizing options on button sub-element | 5.2 |
| Border on titles | Enable Border options on title sub-element | 5.2 |
| Animation on images | Enable Animation options on image sub-element | 5.2 |
| Transform on any sub-element | Enable Transform options via Compose Settings | 5.2 |
| Spacing on any sub-element | Enable Spacing options via Compose Settings | 5.2 |
| `input:focus` / `input:checked` / `input:active` styling | Use the pseudo-class tabs in field design | 5.3 |
| `aspect-ratio: 16/9` on images | Sizing > Aspect Ratio | 5.5 |
| `object-fit` / `object-position` on cropped images | Framing settings | 5.5 |
| Image-specific options on non-image modules | Composable settings for image option groups | 5.5 |
| Nested presets (e.g., button border inside CTA preset) | Nested Option Presets | 5.3 |
| Repeated `linear-gradient()` values across elements | Gradient Variables | 5.7 |
| `background-clip: text` gradient/image text fills | Gradient + image text fill controls | 5.7 |
| `-webkit-text-stroke` on headings | Text-stroke controls | 5.7 (expanded 5.9) |
| `::after`-based tooltip CSS | Tooltip module | 5.8 |
| `font-variation-settings` / variable font axes | Variable Fonts controls | 5.9 |
| Drop caps (`::first-letter`), `column-count`, `hyphens` | New typography options | 5.9 |
| `grid-template-*` / `grid-column: span` layouts | CSS Grid Editor (start/end/span offsets) | 5.9 |
| Custom JS loop filtering | Post Filter + Post Filter Item modules | 5.10 |
| `align-items` overrides on rows/columns | Flexbox `alignItems` classes + builder setting | 5.11 |
| `backdrop-filter: blur()` glass panels, `filter: invert()` / `sepia()` | Design > Filters (backdrop blur, invert, sepia controls) | 5.12 |
| Hiding/showing Contact Form `<label>` elements with CSS | Contact Form > Show Labels toggle (+ Label Text styles now apply) | 5.13 |
| Custom slide counter / progress bar CSS on Sliders | Slider swipe-controls bar (formatted counts, segmented progress, swipe label) | 5.13 |
| `display` / `gap` / flex unit tweaks via custom CSS | LayoutStyle emits the full unit set for display, gaps, and flex | 5.13 |
| Showing/hiding Email Optin or Comments labels with CSS | Show Labels toggle on Email Optin + Comments | 5.14 |
| Custom slide counter / progress CSS on Post Sliders | Post Slider swipe-controls bar | 5.14 |
| Per-instance CSS overrides on a global module | Component selective sync ("Make Editable on Instances") or a Slot | 5.15 |
| Accordion-style mobile submenu CSS/JS | Menu > Collapsible Mobile Menu | 5.16 |
| Custom icon font `@font-face` + `.et-pb-icon` `content` overrides | Icon Manager (import SVGs or WOFF2/WOFF/TTF/OTF icon fonts) | 5.17 |
| Per-element `clamp()` / `calc()` fluid sizing in custom CSS | Number variables + Variable Math in builder fields (`clamp([Min], 7vw, [Max])`) | 5.18 |
| `position: static !important` to undo a module's positioning | Position > Static option | 5.19.1 |
| Class-toggle dark mode (`.dark-mode` + JS) / alternate brand themes | Variable Groups & Modes + Toggle / Add / Remove Mode interactions | 5.20 / 5.20.1 |
| Dropdown menu animation CSS | Dropdown module menu animation options | 5.20 |

**When CSS is still needed:**
- Complex selectors (`:has()`, sibling combinators, attribute selectors)
- Pseudo-elements (`::before`, `::after`) beyond what Free-Form CSS offers
- `@media` queries for preference queries (`prefers-reduced-motion`, `prefers-color-scheme` — Variable Modes are assigned manually or by interaction, not by OS preference)
- Custom `@keyframes` animations
- Cross-element relationships
- Canvas/popup styling
- Custom-styled checkboxes/radios with visual UI distinct from the native input

## Known Divi 5.x CSS Bug Fixes (Version History)

If a user reports one of these symptoms, check whether their Divi version predates the fix.

### Fixed in 5.2
- Box shadow inherited hover states breaking due to empty string values overwriting presets
- Transform Scale handle drag corrupting `calc()` function values and CSS variable values
- Broken CSS on pages with loops if a paginated page was visited before the main loop page

### Fixed in 5.3 (April 24, 2026 — 69 fixes total)
- Sticky/locked module rendering performance regressions
- Visual Builder loading speed (deferred assets + lazy-loading of editor chunks)
- Form field option inconsistencies across modules

### Fixed in 5.5 (May 12, 2026 — 58 fixes total)
- Grid class parity for `first_in_row`, `last_in_row`, `on_last_row` selectors
- Flex/Grid layout row height application
- Border inheritance corrections
- CSS variable application for background images

### Fixed in 5.6 (May 25, 2026 — 109 changes total)
- Decimal values in Section Divider Horizontal Repeat field (0.6x now accepted)
- Grid Auto Columns/Rows accept full CSS track values beyond single numeric sizes
- Global number and font variables render correctly on frontend
- Responsive padding calculations corrected for columns with child modules
- Background videos no longer load on devices where the module is removed

### Fixed in 5.7 (June 10, 2026 — 72 fixes total)
- Border-radius clipping broken for complex values (e.g., `clamp()`)
- Icon module background color stretching across the full column width in flex layouts
- Unit synchronization in Transform Scale fields
- Image module aspect ratio targeting for portrait videos
- Visual Builder save failures after extended idle periods (stale nonces)

### Fixed in 5.8 (June 20, 2026 — 66 fixes total)
- False CSS linter errors for nested selectors without `&` in Free-Form CSS and CodeMirror CSS fields
- Incorrect heading font sizes on frontend + Visual Builder when Text modules use option group presets
- Migrated background gradients rendering with wrong length units (units now preserved)
- Contact Form 7 Styler button icon and rounded corners on hover
- Slider module control layering — arrows/navigation now stay above high-z-index content
- Cache bugs causing styles to intermittently disappear
- LiteSpeed Cache purging entire entry sets instead of just the edited page

### Fixed in 5.9 (July 13, 2026 — 65 fixes total)
- Grid layout consolidation when switching a container from flex to grid
- Button line color/style unavailable in hover and sticky states
- Section visibility issues with animations
- Blurb image alignment with percentage-based widths
- CSS numeric field values lost in settings modals

### Fixed in 5.10 (August 11, 2026 — 85 fixes total)
- Custom attributes declaring duplicate `class`/`style` names now merge instead of dropping entries
- Theme Builder layout custom CSS not outputting on search results pages
- Column sizing broken when row horizontal gap uses global variables
- Post Slider Dark/Light text color specificity across the breakpoint ladder
- Fluid breakpoint sizing in the Visual Builder corrected (desktop 1025px, tablet-wide 981px, tablet 861px, phone-wide 768px preview widths)

### Fixed in 5.11 (August 15, 2026 — 18 fixes total)
- List items in Text module rich-text fields now inherit body text styles
- Circle Counter margin spacing in flex containers without stretch alignment
- Image module "Grow to Fill" shrinking instead of filling columns when lightbox is enabled
- Global Color circular references crashing the Visual Builder
- Desktop breakpoint zoom defaulting incorrectly when the widescreen breakpoint is enabled
- Theme Builder Shop page rendering with WooCommerce 11.0

### Fixed in 5.12 (September 4, 2026 — 71 fixes total; introduced AI Agents)
- A CSS class from an Element/Attributes preset overrode the local module class on the frontend (now merged)
- Module presets defining interactions, custom main-wrapper attributes, or CSS classes now emit them on the frontend wrapper
- Module-level background gradients could output invalid CSS and fail to override element-preset gradients
- Timeline Item responsive content always rendered the desktop version on the frontend
- Post Filter Item search/control fields not rendering when field settings were changed on responsive views
- Contact Form field Border, Box Shadow, and Filters now apply to the field wrapper; radio/checkbox Spacing padding persists after reload
- Blog grid featured images rendered at 400×284 instead of 400×250; Portfolio image height applied to the wrapper instead of the image
- Global number variables entered without a unit missing from most number-field pickers
- Saving a page / opening the Visual Builder purged the entire third-party page cache on Cloudways-style hosts
- WooCommerce bulk edit timeouts (repeated Divi CSS cache clearing on every product save); checkout timeout / payment-method error on the confirmation page
- Charts module frontend JS bundle reduced; shared Sass color functions modernized (no visual change)
- WordPress 7.1: block-editor styles/assets in the iframed editor, missing "Use The Divi Builder" buttons

### Fixed in 5.13 (September 14, 2026 — 65 fixes total; 5.13.1 on September 18 refreshed Divi AI models)
- Expanded LayoutStyle unit coverage for `display`, gap, and flex CSS emission
- Free-Form custom CSS migrated from Divi 4 now applies on the frontend and matches the Visual Builder
- Theme Builder header/footer content-area backgrounds no longer affect native page content
- Preset custom ID attributes now appear on the frontend for modules using a module preset; preset options no longer inherit parent values as defaults; default preset design changes live-preview correctly
- Group Carousel item alignment for custom-width Groups (left/center/right); Testimonial grid column count applies to the description area only
- Contact Form gained a **Show Labels** option, and Label Text styles now apply to field labels
- Slider gained a swipe-controls bar (formatted slide counts, segmented progress, customizable swipe label)
- Hidden modules discarded by Conditional Display no longer load runtime assets or extracted webfonts
- Sticky posts no longer repeat on every Blog pagination page
- Visual Builder on WordPress VIP (CodeMirror styles from blocked `node_modules` URLs)
- Security: SSRF in Divi Cloud token refresh and layout export, unsanitized text-effects image-fill values reaching generated CSS, non-admins changing site-wide AI defaults

### Fixed in 5.14 (September 28, 2026 — 97 fixes; beta phases declared over)
- Column Module Elements custom CSS now overrides the responsive block-row gutter and stacked-width rules on phone layouts (including default-flex block rows)
- Theme Options Custom CSS no longer loads in the Visual Builder's top window (stopped restyling the builder UI)
- Sticky-state Custom CSS overrides now apply on custom post type pages
- Block Row gutter widths ignored on the frontend when another Row used an Element Preset with a different gutter
- Parallax backgrounds jumping with transform animations; Circle Counter spacing in flex layouts; Image module SVG logos with height/max-height
- Blog image height applied to the wrapper; Blurb grid column styles applied twice; Contact Form Small Caps styling input text instead of labels
- Google variable fonts (e.g., Playfair Display) rendering a fake italic instead of the true italic
- Element Preset background image disappearing with a gradient; Visibility staying enabled after removing a preset
- Map modules failing on the frontend with Critical CSS enabled when a body Map and a Theme Builder Map shared a parser ID
- Theme Builder: global modules removed from body layouts during Divi 5 migration; saves failing on sites with many presets
- Security: unescaped Tabs titles, Testimonial portrait URLs reaching inline background styles, Audio cover stored XSS, contributor shortcode execution via builder AJAX

### Fixed in 5.15 (October 9, 2026 — 89 fixes; 5.15.1 on October 10)
- Global modules became Components (automatic conversion); detached attributes inherit the component's defaults
- Frontend Module Elements custom CSS output for Post Filter and Post Filter Item
- Background Patterns and Masks not rendering from Element Presets or Background Option Group Presets; preset-inherited background blend modes
- Frontend styles breaking when a spacing value contained an invalid character
- Custom z-index ignored while sticky; Row sticky background colors inside a sticky Section
- Post Carousel item title composable settings applied to the module wrapper; Group Carousel equal-height now always emits its flex rules
- Gallery Slider Image Design styles (width, alignment, border, box shadow) now render on the photos; inline SVG stroke color/width in SVG and Code modules
- 5.15.1: Blurb justify-content with min-height/height; Pricing Tables Vertical Gap 0; Tooltip stays with its target on scroll; Contact Form mail-header injection (security)

### Fixed in 5.16 – 5.17 (October 16 and 22, 2026)
- 5.16: Tabs backgrounds not filling module height; Tabs child parallax jumping; fluid variable previews showing endpoints in the wrong Clamp Min/Max columns
- 5.17: native icons switched to WOFF2; Button Option Group preset spacing restored on standalone Buttons; Gallery grid images too small on tablet/phone with gutter width 1; SVG module Sticky-state graphic; Theme Builder animated absolutely-positioned sections disappearing on tablet/phone; Vimeo empty space from fluid-wrapper padding; unsafe custom attributes applied by preset interactions (security)

### Fixed in 5.18 (October 27, 2026; 5.18.1 October 28; 5.18.2 November 2)
- Presets omit CSS IDs and `id` custom attributes on the frontend wrapper (duplicate-ID fix); classes, interactions, and wrapper attributes still emitted
- Parallax background blend mode applies to the parallax element; Conical gradients gained the missing Gradient Position control
- Sticky-state Custom CSS for Menu / Fullwidth Menu inside sticky parents; Filterable Portfolio custom CSS for filters and images
- Contact Form grid applying the column layout twice; Menu font size ignoring the Customizer body text size
- Security: stored XSS via Tabs titles; custom HTML event handlers from global presets appearing on unrelated modules; contributors changing the default color palette
- 5.18.1: Theme Additional CSS loading a second stylesheet that skipped Theme Builder layout styles; background images disappearing under a global gradient; local heading underline styles not overriding presets; nested Icon modules inheriting the parent icon font; users who could edit posts publishing a TB layout over the global header/footer (security)
- 5.18.2: SVG module hover fill/stroke applied to the whole SVG; Responsive Video aspect ratio lost after orientation change; gradient directions using Number variables; default row presets overriding local width

### Fixed in 5.19 (November 6, 2026; 5.19.1 November 18)
- Accordion/Toggle body text color overrides; transform transitions with hover borders; CTA ignoring a Button group preset icon
- Image module Force Fullwidth ignoring Tablet/Phone overrides; button backgrounds with gradient text effects; gradient variable names in module settings
- Module-level flash of incorrect frontend styles; orphaned Slot modules after detaching Components
- Unnecessary MultiView and Waypoints script loading removed; deprecated jQuery `resize` bindings replaced
- 5.19.1: **Static** positioning option added; deleted components no longer render local instances; flash of incorrect styles from global CSS variables loading late; cleared transform values generating invalid CSS that blocked other transforms; entrance animations conflicting with native CSS sticky; Element presets overriding Option Group Presets; duplicate section CSS from overlapping default presets; background images vanishing when saved parallax settings omit an enabled value

### Fixed in 5.20 (December 3, 2026; 5.20.1 December 5)
- Stacked Option Group Presets (including Free-Form CSS) publish in authored priority order, negative priorities included
- Published preset CSS targeting for Link wrappers; Button / Box Shadow / Position / Sticky Position / Transform / Border / Accordion Body Text preset inheritance
- Legacy CSS classes missing from Attributes settings restored; custom HTML attribute merging; stray render attributes removed from Button presets
- Stale or missing generated CSS cache files recovered; overlapping requests no longer restore outdated styles; global variable styles no longer regenerated on cached pages
- Above-the-fold module base styles deferred on pages with reusable components; Testimonial layouts breaking while deferred styles load
- Sticky controls at extra responsive breakpoints; SVG module stroke width/color; Number Counter default colors; Japanese locale requesting retired Google Fonts
- Accessibility: Blurb icon links get readable names; Group Carousel arrows respond to Enter/Space
- Security: layout imports bypassing uploaded-CSS sanitization and changing custom CSS; internal canvas posts exposed via the default REST API
- 5.20.1: custom CSS layering for sticky Theme Builder headers; excerpt styles dropped when excerpts were generated before render; gradient images and translucent backgrounds on older iPads; parallax gaps behind transparent headers and on TB footer backgrounds; heading presets keeping a custom hover line-height after reset; unnecessary full-cache purges on Add Page / draft save; several permission fixes (Theme Builder duplication, library exports, password-protected images in archives)

### Fixed in 5.21 (December 22, 2026)
- Custom CSS assigned to disabled breakpoints applying in the Visual Builder and on the front end
- Overlapping text when font size is increased while line height is left at the default (field-verified on a live 5.21.0 site, 2026-12-23: such Text modules now print `line-height:var(--et_global_body_font_height,1.7em)` on `.et_pb_text_N>.et_pb_text_inner`; measured pages came out 1–2px shorter at phone width)
- Missing safe font fallbacks with global font variables; Customizer heading and body fallbacks when the webfont is unavailable (field-verified: both `font-family` rules now end in `,Helvetica,Arial,Lucida,sans-serif`)
- Module font-weight defaults not following Theme Customizer settings; global font-weight variables differing between builder and frontend
- Row Alignment affecting rows inside Flex layouts; alignment and sizing in imported layouts; Specialty section Flex row and nested Block row widths; unset nested Flex row gaps not following the parent; text alignment for Flex / Grid Buttons
- Blog Grid default layout now shows three columns on desktop, two on tablet, one on phone
- Image module disappearing on smaller screens after a larger breakpoint was disabled; Blog featured images, pagination and Read More links flashing at widths where they are disabled
- Search and cart icons wrapping away from inline-centered Menu logos; Theme Builder footers beside the Submit button on full-width password-protected pages
- Migrated Text alignment appearing in editable CSS classes; inherited Button icons appearing on hover after icons were disabled in the Customizer
- Background image repeat differing between builder and frontend with presets; custom Page Settings z-index ignored on pages without a Theme Builder wrapper
- Cache: eligible ordinary posts share cached CSS; shared CSS revisions no longer accumulate; repeated preset CSS on looped Groups prevented
- Blank previews for self-hosted MP4 videos on iOS with no overlay

### Pattern
If a user is on a Divi version older than the fix for their issue, the answer is "update Divi." For users who can't update (compatibility constraints, third-party module dependencies), provide a workaround appropriate to their version.

## Error Messages Reference

| Error | Cause | Fix |
|-------|-------|-----|
| "Property ignored" | Low specificity | Add `!important` or increase specificity |
| "Unknown property" | Typo or unsupported | Check property name |
| "Expected RBRACE" | Missing `}` or selectors in Module Element field | Use Free-Form CSS for full rulesets |
| "Unexpected token" | Syntax error | Check semicolons, braces, quotes |
| Styles not applying | Wrong CSS location or cache | Check format (Code Module needs `<style>`, Theme Options does not). Clear cache. |
| Transform values corrupted | Dragging Scale handles corrupts calc()/var() values | Re-enter values manually (fixed in 5.2) |
| Box shadow hover broken | Empty string values overwrite presets | Update to 5.2, or set explicit hover shadow |
| Loop page CSS missing | Pagination cache conflict | Clear Static CSS; fixed in 5.2 |
| Linter errors on valid nested CSS | False positives on nested selectors without `&` in Free-Form CSS | Update to 5.8 — the CSS is valid, the linter was wrong |
| Styles intermittently disappearing | Cache bugs in Dynamic CSS pipeline | Update to 5.8/5.9 (multiple cache fixes); clear Static CSS |
| Custom class from Attributes panel missing on frontend | Preset class overrode local class (pre-5.12) | Update to 5.12; or set the class in only one place |
| Migrated Free-Form CSS works in builder, not frontend | Migrated free-form CSS not emitted (pre-5.13) | Update to 5.13; bridge via Theme Options CSS meanwhile |
| Preset custom ID missing on frontend | Not emitted before 5.13; **intentionally omitted again from 5.18** (duplicate-ID fix) | Set the ID on the module directly, or target a preset class |
| Former global module instance now shows the shared value | 5.15: detached settings inherit the component value (used to render empty) | Set an explicit local value on the instance |
| Component vanished from pages | Its component was deleted (5.19.1+ no longer renders orphaned instances) | Replace or detach instances before deleting a component |
| Different stacked preset wins after updating | 5.20 publishes stacked Option Group Presets in authored priority order | Reorder presets; remove `!important` added for the old order |
| Theme Options CSS no longer affects builder UI | By design since 5.14 (no longer loads in the builder's top window) | Use Workspaces or an admin-only stylesheet |
| Wrong colors flash on load, then correct | Global CSS variables loading late (pre-5.19.1) | Update to 5.19.1+; clear Static CSS |
| Toggled dark mode lost on reload | Mode interactions don't persist (5.20.1) | Set `data-divi-mode-colors` from a script with localStorage / `matchMedia` |
| Imported layout changed site custom CSS | Layout-import CSS sanitization bypass (pre-5.20) | Update to 5.20+ before importing third-party layouts |

## Compatibility Modes

### Advisory Mode (Default)
- Reports issues as warnings
- Suggests fixes
- Allows proceeding with warnings

### Strict Mode
- Reports issues as errors
- Requires fixes before proceeding
- Blocks incompatible CSS

Configure in `.claude/divi5-toolkit.local.md`:
```yaml
validation_mode: advisory  # or "strict"
```

## Reference Files

For complete details, see:
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-compatibility/references/unit-conversions.md` — CSS unit support, conversion tables, fluid responsive patterns
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-performance/SKILL.md` — Critical CSS, Dynamic CSS, Inline Stylesheets, cache plugin compatibility
- `${CLAUDE_PLUGIN_ROOT}/skills/divi5-performance/references/core-web-vitals.md` — LCP/INP/CLS diagnostics with Divi-specific causes and fixes

## Resources

- [Elegant Themes Help Center](https://help.elegantthemes.com)
- [Divi 5 Changelog](https://victorduse.com/divi-5-changelog/)
- [Divi Changelog (per-version dates)](https://www.divichangelog.com/divi-update/divi-5)
- [D5 Extension Examples](https://github.com/elegantthemes/d5-extension-example-modules)
- [D5 Dev Tool](https://github.com/elegantthemes/d5-dev-tool)
- [WP Zone Divi CSS Guide](https://wpzone.co/the-divi-css-and-child-theme-guide/)
- [Quiroz.co Divi Snippets](https://quiroz.co/divi-tutorials-much/divi-snippets-css-php/)
