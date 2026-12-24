# Divi 5 CSS Selectors Reference

> **Part of:** the `divi5-css-patterns` skill. See the parent `SKILL.md` for CSS patterns, override strategies, and best practices. Targets Divi 5.21.

## Overview

A complete selector reference for Divi 5's module classes, inner element selectors, override patterns, and Free-Form CSS targeting with the `selector` keyword. Use this when you need to know exactly which class to target for any Divi module.

## Structural Selectors

| Selector | Module | Notes |
|----------|--------|-------|
| `.et_pb_section` | Section | Outer page container |
| `.et_pb_fullwidth_section` | Fullwidth Section | Full-width variant |
| `.et_pb_specialty_section` | Specialty Section | Custom layout |
| `.et_pb_row` | Row | Content row within a section |
| `.et_pb_column` | Column | Grid column within a row |
| `.et_pb_column_1_2` | 1/2 Column | Half-width column |
| `.et_pb_column_1_3` | 1/3 Column | Third-width column |
| `.et_pb_column_1_4` | 1/4 Column | Quarter-width column |
| `.et_pb_column_2_3` | 2/3 Column | Two-thirds column |
| `.et_pb_column_3_4` | 3/4 Column | Three-quarter column |
| `.et_pb_module` | Module | Generic module container |

## Content Module Selectors

### Text & Typography
| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_text` | Text | `.et_pb_text_inner`, `.et_pb_text_inner p` |
| `.et_pb_module h1` | Heading H1 | Use with module prefix |
| `.et_pb_module h2` | Heading H2 | Use with module prefix |
| `.et_pb_module h3` | Heading H3 | Use with module prefix |
| `.et_pb_module h4` | Heading H4 | Use with module prefix |

### Buttons
| Selector | Module | Notes |
|----------|--------|-------|
| `.et_pb_button` | Button | Needs `body` prefix + `!important` |
| `.et_pb_button:hover` | Button Hover | Hover state |
| `.et_pb_button:focus` | Button Focus | Focus state |
| `.et_pb_button_module` | Button Module | Module wrapper |

### Media
| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_image` | Image | `.et_pb_image_wrap` |
| `.et_pb_video` | Video | `.et_pb_video_overlay` |
| `.et_pb_gallery` | Gallery | `.et_pb_gallery_item` |
| `.et_pb_audio_module` | Audio | `.et_pb_audio_module_content` |

### Cards & Content Blocks
| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_blurb` | Blurb | `.et_pb_blurb_content`, `.et_pb_blurb_container`, `.et_pb_main_blurb_image` |
| `.et_pb_promo` | CTA | `.et_pb_promo_description` |
| `.et_pb_testimonial` | Testimonial | `.et_pb_testimonial_description` |
| `.et_pb_pricing` | Pricing Table | `.et_pb_pricing_heading`, `.et_pb_pricing_content_top` |

### Interactive
| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_toggle` | Toggle | `.et_pb_toggle_title`, `.et_pb_toggle_content` |
| `.et_pb_accordion` | Accordion | Same as Toggle |
| `.et_pb_tabs` | Tabs | `.et_pb_tab`, `.et_pb_tabs_controls` |
| `.et_pb_slider` | Slider | `.et_pb_slide`, `.et_pb_slide_content` |
| `.et_pb_countdown_timer` | Countdown | `.et_pb_countdown_timer_container` |
| `.et_pb_counter` | Counter Bar | `.et_pb_counter_container`, `.et_pb_counter_amount` |
| `.et_pb_number_counter` | Number Counter | `.percent` |

### Forms & Utility
| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_contact_form` | Contact Form | `.et_pb_contact_field` |
| `.et_pb_cf7_styler` | Contact Form 7 Styler (5.3) | `.et_pb_cf7_styler_inner` — renders + styles CF7 inside Divi; use builder controls before writing CF7 CSS manually |
| `.et_pb_search` | Search | `.et_pb_s` (input field) |
| `.et_pb_login` | Login | `.et_pb_login_form` |
| `.et_pb_social_media_follow` | Social Follow | `.et_pb_social_media_follow_network_link` |
| `.et_pb_blog_grid` | Blog (Grid) | `.et_pb_post`, `.et_pb_post_content` |
| `.et_pb_portfolio` | Portfolio | `.et_pb_portfolio_item` |
| `.et_pb_map` | Map | `.et_pb_map_container` |
| `.et_pb_widget_area` | Sidebar | Standard WP widget classes |
| `.et_pb_comments_module` | Comments | Standard WP comment classes |
| `.et_pb_divider` | Divider | `.et_pb_divider_internal` |
| `.et_pb_code` | Code | `.et_pb_code_inner` |

## New Divi 5 Modules

These are new modules introduced in Divi 5 (selectors may vary — inspect in DevTools):

| Module | Purpose | Notes |
|--------|---------|-------|
| Group | Container for grouping modules | Shared styles, logical structure |
| Carousel Group | Flexible slider | Any module per slide, autoplay, custom nav |
| Before/After Image | Image comparison slider | Interactive two-image compare |
| Canvas Portal | Off-canvas content | Overlays, side panels, popups, drawers |
| Dropdown | Drop-down content | Custom interactions, flexible structure |
| Icon List | Lists with icons | Per-item icons, global style management |
| Link | Standalone link | For custom navigation menus |
| Lottie | Animation module | Lottie JSON animations with controls |

## Divi 5.6 New Modules (May 2026)

Selectors for the five modules added in 5.6. The outer selectors are confirmed; inner element selectors are based on observed markup patterns — verify in DevTools if the module ships an update.

| Selector | Module | Inner Selectors |
|----------|--------|-----------------|
| `.et_pb_timeline` | Timeline | `.et_pb_timeline_track`, `.et_pb_timeline_event`, `.et_pb_timeline_marker`, `.et_pb_timeline_content`, `.et_pb_timeline_date`, `.et_pb_timeline_title`, `.et_pb_timeline_body` |
| `.et_pb_breadcrumbs` | Breadcrumbs | `ol`/`ul`, `li`, `li.current`, `li.home`, `a` — Home Link uses separate builder settings |
| `.et_pb_svg` | SVG | `svg`, `svg path`, `svg circle`, `svg rect` — use `currentColor` pattern for color inheritance |
| `.et_pb_table_of_contents` | Table of Contents | `.et_pb_toc_title`, `ol`/`ul`, nested `ol ol`/`ul ul`, `a`, `a.is-active` |
| `.et_pb_instagram_feed` | Instagram Feed | `.et_pb_instagram_item`, `.et_pb_instagram_item img`, `.et_pb_instagram_overlay`, `.stat` |

See `examples/new-modules.css` for complete styling patterns for each 5.6 module.

## Divi 5.8 – 5.11 New Modules (June – August 2026)

Modules added on the weekly release cadence after 5.6. Wrapper class names follow the standard `et_pb_*` convention but several of these modules are new — **verify all selectors in DevTools before shipping CSS against them.**

| Selector | Module | Notes |
|----------|--------|-------|
| `.et_pb_tooltip` | Tooltip (5.8) | Tooltip content styled via module design controls; look for a `[role="tooltip"]` inner element |
| `.et_pb_post_filter` | Post Filter (5.10) | Front-end Loop Builder filter form; standard `select`/`input` elements inside |
| `.et_pb_post_filter_item` | Post Filter Item (5.10) | Individual filter control within a Post Filter |
| `.et_pb_charts` | Charts (5.11) | Renders into canvas/SVG; series colors set in the tabular data editor, not CSS |
| `.et_pb_gravity_forms` | Gravity Forms (5.11) | Wraps standard GF markup — `.gform_wrapper`, `.gfield`, `.gform_button` work inside the module scope |
| `.et_pb_imagely_gallery` | Imagely Gallery (5.11) | Wraps NextGEN gallery markup |
| `.et_pb_payment_button` | Payment Button (5.11) | Shares Button design parity — `body .et_pb_button` override patterns apply |

Flexbox note (5.11+): Column, Section, Row, and Group modules emit CSS classes reflecting their `alignItems` setting — inspect before overriding alignment.

## 5.12 – 5.13 Selector Notes (September 2026)

No new modules, but three changes affect what you can target:

| Change | Since | What it means for selectors |
|--------|-------|-----------------------------|
| Presets emit their CSS classes on the frontend wrapper, merged with the module's own Attributes class | 5.12 | `.et_pb_blurb.preset-card.my-featured` is valid — both classes are present. Before 5.12 the preset class replaced the local one. |
| Preset custom ID attributes are output on the frontend | 5.13 (reverted in 5.18) | `#hero-cta` set in a preset existed in the DOM on 5.13–5.17 only. **5.18+ omits preset CSS IDs and `id` attributes** — target a preset class instead. |
| Contact Form `<label>` elements can be shown/hidden via **Show Labels** | 5.13 | Target `.et_pb_contact_form label` only for typography beyond the Label Text controls; never `display: none` them for layout. |
| Slider swipe-controls bar | 5.13 | New inner elements for slide count / progress / swipe label — inspect in DevTools before styling; most of it is design-controlled. |
| Migrated Divi 4 Free-Form CSS is emitted on the frontend | 5.13 | `selector`-based rules from migrated pages now work without a Theme Options duplicate. |

## 5.14 – 5.20 Selector Notes (September – December 2026)

One new module (Slot, 5.15) and several changes that affect what you can target. Component, Slot, Icon Manager and Variable Mode markup below was **field-verified on a live 5.20.1 site (2026-12-21)**.

| Change | Since | What it means for selectors |
|--------|-------|-----------------------------|
| Global modules became **Components**; every setting (including CSS) is shared by default | 5.15 | **No wrapper, class, or data attribute** — instances render as plain modules, each with its own order classes (`.et_pb_row_2`, `.et_pb_row_3`). A rule added inside a Component hits every instance. For one instance, add a class in an Attributes field made **Editable on Instances**. Never key on order classes. |
| **Slot** module (only inside Components; block `divi/global-slot`) | 5.15 | Filled Slot: `<div class="et_pb_global_slot_N et_pb_global_slot et_pb_group et_pb_module et_flex_group">` — target `.et_pb_global_slot`. **Empty Slots output nothing** (but still consume an order-class index). |
| Deleted components no longer render their instances | 5.19.1 | CSS for a deleted component's markup silently stops matching — check that the component still exists before debugging selectors. |
| Email Optin and Comments **Show Labels** | 5.14 | Same rule as Contact Form: style real `<label>` elements via Label Text controls; don't toggle them with `display`. |
| Column Module Elements CSS outranks phone gutter / stacked-width rules | 5.14 | Phone overrides on columns no longer need `!important` to beat block-row gutter rules. |
| Post Filter / Post Filter Item Module Elements CSS emitted on the frontend | 5.15 | Element-level custom CSS on these modules now reaches the live page. |
| Menu **Collapsible Mobile Menu** | 5.16 | Nested mobile submenus get native collapse markup — inspect before replacing hand-rolled submenu toggles. |
| Icon Manager custom SVG icons | 5.17 | Same `.et-pb-icon` span (zero-width-space glyph); the SVG is a CSS `mask-image` filled with `background-color: var(--divi-icon-svg-color)` (default `currentColor`) and sized by `--divi-icon-svg-size` (default `1em`). `color` / `font-size` work; SVG fills are ignored. |
| Presets omit CSS IDs and `id` custom attributes | 5.18 | See the 5.13 row above — classes, interactions, and wrapper attributes still emit. |
| Variable Modes on elements | 5.20 | Moded elements carry `data-divi-mode-colors="vm-<id>"` (or `-numbers`, etc.). `[data-divi-mode-colors="vm-<id>"] .my-card {}` works but IDs are random per site — prefer binding values to variables so modes flow through. Toggle/Add/Remove Mode interactions only flip this attribute. |
| Stacked Option Group Presets publish in authored priority order | 5.20 | Free-Form CSS from stacked presets now cascades in the order shown in the builder (negative priorities included). |
| Legacy CSS classes restored in Attributes settings; custom HTML attribute merging fixed | 5.20 | Classes that went missing from migrated modules' Attributes are back — re-check selectors you rewrote to work around it. |

## 5.21 Selector Notes (December 2026)

**Field-verified on a live 5.21.0 site, 2026-12-23.**

| Selector | Since | What it is |
|----------|-------|------------|
| `.et_pb_menu__d5_inline_logo_layout`, `.et_pb_menu__inline_logo_grouped`, `.et_pb_menu__logo-slot` | 5.21 | Menu module, inline centered logo style; new rules apply from 981px |
| `.et_pb_text_legacy_alignment` | 5.21 | Excluded by the alignment rules: `.et_pb_module.et_pb_text_align_left:not(:where(.et_pb_text_legacy_alignment))` (same for center, right, justified); specificity unchanged |
| `.header-logo-container` | 5.21 | Fullwidth Header logo wrapper; new rules are wrapped in `:where()`, e.g. `:where(.et_pb_fullwidth_header_0 .header-content .header-logo-container)`, so a plain selector overrides them |
| `.et_password_protected_form` | 5.21 | Password form; new base rule `display:flow-root` |

## Free-Form CSS Targeting (Divi 5)

Use the `selector` keyword in Free-Form CSS fields:
```css
/* Target the current element */
selector { background: #f5f5f5; }

/* Target child elements */
selector h4 { color: red; }
selector p { max-width: 60ch; }
selector .et_pb_text_inner { padding: 20px; }

/* Pseudo-classes */
selector:hover { transform: scale(1.02); }
selector:first-child { margin-top: 0; }

/* Pseudo-elements */
selector::before { content: ''; display: block; }
```

## Override Patterns

### Button Override (Required Pattern)
```css
body .et_pb_button {
  background-color: #000000 !important;
}
body .et_pb_button:hover {
  background-color: #222222 !important;
}
```

### Section Override
```css
.et_pb_section.my-class {
  background-color: #1d1f22 !important;
}
```

### Text Override
```css
.et_pb_text.my-class .et_pb_text_inner p {
  max-width: 60rem;
  color: #222222;
}
```

### Heading Override
```css
body .et_pb_module h2 {
  font-family: 'Playfair Display', serif !important;
  color: #3f445e !important;
}
```

## Responsive Breakpoints

| Breakpoint | Width | Active by Default |
|------------|-------|-------------------|
| Phone | 767px | Yes |
| Phone Wide | 860px | No |
| Tablet | 980px | Yes |
| Tablet Wide | 1024px | No |
| Desktop | (base) | Yes |
| Widescreen | 1280px | No |
| Ultra Wide | 2560px | No |

## Tips for Overriding

1. **Use `body` prefix** for buttons — `body .et_pb_button`
2. **Use `!important`** on Divi module styles
3. **Use custom classes** instead of numbered selectors
4. **Use Free-Form CSS** with `selector` keyword for per-element targeting
5. **Test active breakpoints** — only 3 are on by default
6. **Check DevTools** — identify which layer overrides your CSS
7. **Use Semantic Elements** to change HTML tags without code
8. **Use Custom HTML Wrappers** instead of Code Modules for structural needs
