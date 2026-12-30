# Application Theme Token Map

This document is the **single canonical dictionary** of CSS custom properties in the system. No other Markdown document should duplicate full token tables.

## Layer Separation
1. **Palette & Tailwind Color Guardrail (`app/styles/colors.css`):** Derives 50–950 OKLCH ramps (`*-muted = *-50`, `*-fade = *-200`) from base seeds and locks Tailwind to approved tokens (`--color-*: initial;`).
2. **Editable Base Inputs (`app/styles/theme-base.css` & `serializeSysThemeCss`):** Raw `:root` and `.dark` shadcn-compatible inputs ONLY (palette seeds, semantic colors, charts, sidebar, font slots, typography knobs, base `--radius-*` scale, optional `--ratio-*` surface multipliers, `--spacing`, control scale, and shadow primary knobs).
3. **Derived Application Tokens (`app/styles/theme-calculations.css`):** Immutable `--ap-*` tokens that always consume base inputs via `calc()`, `clamp()`, `max()`, `color-mix(in oklch, ...)`, and `oklch(from ...)`, plus `@layer components` guardrails (`.type-lockup`, toolbars) and consolidated `@theme inline` scales.
4. **Control & Utility Engine (`app/styles/utilities.css` & `app/styles/keyframes.css`):** Composable button/pill size utilities (`btn-*`, `pill-*`), variant/state layer (`control-filled`/`outline`/`translucent`/`transparent`), switchable color schemes (`control-color-*`), and `@theme` keyframe animations with `prefers-reduced-motion` guardrails.

---

## 1. Base Theme Inputs (`theme-base.css`, Serialized Per Tenant)

| Category | Tokens | Notes |
| :--- | :--- | :--- |
| **Palette Seeds** *(placeholder)* | `--mist-base`, `--ash-base`, `--paper-base`, `--alpine-linen-base`, `--nude-ember-base`, `--bandana-red-base`, `--oxblood-base`, `--oxidized-teal-base`, `--lake-forest-base`, `--lodge-yellow-base`, `--whiskey-sour-base`, `--copper-base`, `--cowboy-umber-base`, `--smoke-base` | Each feeds `--<name>-500` in `colors.css` to derive its full 50–950 OKLCH ramp. |




| **Semantic Colors** ||
| :--- 	  | :--- 			| :--- 				| 
| `--background`  |  `--foreground` 			|  
| `--card`		  |  `--card-foreground` 		|  
| `--popover` 	  |  `--popover-foreground`		|   
| `--primary` 	  |  `--primary-foreground`  	|  
| `--secondary`   |  `--secondary-foreground`   |  
| `--accent` 	  |  `--accent-foreground` 		|  
| `--destructive` |  `--destructive-foreground` |  
| `--muted` 	  |  `--muted-foreground` 		|


| **Semantic Colors** |||
| :--- 	  		  | :--- 			| :--- 				|   
| `--border` 	  |  `--input` 		| 	`--ring` 		| 

Emitted for both `:root` (`color-scheme: light`) and `.dark` (`color-scheme: dark`). |





| **Charts** |||
| :--- 	  | :--- 			| :--- 								| 
| Color 1 | `--chart-1`		| Data visualization series colors. |
| Color 2 | `--chart-2` 	| Data visualization series colors. |
| Color 3 | `--chart-3` 	| Data visualization series colors. |
| Color 4 | `--chart-4` 	| Data visualization series colors. |
| Color 5 | `--chart-5` 	| Data visualization series colors. |


| **Sidebar** | `--sidebar`, `--sidebar-foreground`, `--sidebar-primary`, `--sidebar-primary-foreground`, `--sidebar-accent`, `--sidebar-accent-foreground`, `--sidebar-border`, `--sidebar-ring` | Defined on `:root` (`lake-forest`) and intentionally preserved in `.dark`. |
| **Font Inputs** | `--font-display`, `--font-sans`, `--font-serif`, `--font-mono`, `--font-blockquote`, `--font-emoji`, `--font-accent` | Mapped to `--ap-font-*` application roles in `theme-calculations.css`. |
| **Typography Knobs** | `--heading-base-size`, `--body-base-size`, `--body-ratio`, `--heading-ratio`, `--heading-zoom`, `--tracking-normal` | Controlled via `:root` / scoped container `data-*` attributes and user zoom preferences (`--body-ratio` drives `--text-size-xxs..xl`). |
| **Base Radius Scale** | `--radius`, `--radius-xs`, `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-xl`, `--radius-2xl`, `--radius-3xl`, `--radius-4xl` | Individually editable; defaults derive from `--radius` (`14px`) so paste-in shadcn themes work out of the box. |
| **Surface Radius Multipliers** | `--ratio-card`, `--ratio-button`, `--ratio-pill`, `--ratio-input` | Optional multipliers (`1` default, `--ratio-pill: 999` for full pills) applied in `theme-calculations.css` to derive `--ap-{card,button,pill,input}-radius-xs..xl`. |
| **Spatial, Density & Padding Multipliers** | `--spacing`, `--density`, `--control-scale`, `--button-step-ratio`, `--ratio-card-ptb`, `--ratio-card-plr`, `--ratio-button-ptb`, `--ratio-button-plr`, `--ratio-pill-ptb`, `--ratio-pill-plr`, `--ratio-input-ptb`, `--ratio-input-plr` | Base unit (`0.25rem`), master density (`1`), control scale (`1`), button step (`1.125`), and per-surface vertical (`ptb`) / horizontal (`plr`) padding multipliers. |
| **Border Widths & Multipliers** | `--border-width`, `--ratio-card-border`, `--ratio-input-border`, `--ratio-button-border` | Base border width (`1px`) and per-surface border multipliers (`--ratio-button-border: 2` for `2px` controls). |
| **Shadow Primary Knobs** | `--shadow-distance`, `--shadow-blur`, `--shadow-color`, `--shadow-opacity` | Two primary geometry knobs (`distance`, `blur`) plus color & opacity (`0.14` light / `0.30` dark) driving the full `--ap-shadow-*` elevation ladder. |

---

## 2. Color Palette & Tailwind Mapping (`colors.css`)

- **Guardrail:** `@theme inline` declares `--color-*: initial;` to disable default Tailwind palettes.
- **Ramp Contract:** Every multi-stop palette exposes `--<name>` (`500`), `--<name>-50` through `--<name>-950`, `--<name>-muted` (`*-50`), and `--<name>-fade` (`*-200`), mapped into Tailwind as `--color-<name>*`. Single-stop neutrals (`--mist`, `--ash`) expose `--color-mist` and `--color-ash`.
- **Semantic Tailwind Mappings:** `--color-background`, `--color-foreground`, `--color-card`, `--color-card-foreground`, `--color-popover`, `--color-popover-foreground`, `--color-primary`, `--color-primary-foreground`, `--color-secondary`, `--color-secondary-foreground`, `--color-accent`, `--color-accent-foreground`, `--color-destructive`, `--color-destructive-foreground`, `--color-muted`, `--color-muted-foreground`, `--color-border`, `--color-input`, `--color-ring`, `--color-chart-1`..`5`, and `--color-sidebar*`.

---

## 3. Typography Role, Scale & Tracking Tokens (`theme-calculations.css`)

### Font Family Roles
| Application Token | Source Mapping | Tailwind Utilities (`@theme inline`) | Purpose |
| :--- | :--- | :--- | :--- |
| `--ap-font-body` | `var(--font-sans)` | `font-sans`, `font-body`, `font-ap-body` | Body copy font. |
| `--ap-font-headline` | `var(--font-display)` | `font-display`, `font-headline`, `font-heading`, `font-ap-headline` | Headline / display font. |
| `--ap-font-subheading` | `var(--font-serif)` | `font-serif`, `font-subheading`, `font-ap-subheading` | Subheading font. |
| `--ap-font-button` | `var(--font-serif)` | `font-button`, `font-ap-button` | Button label font. |
| `--ap-font-label` | `var(--font-serif)` | `font-label`, `font-ap-label` | Form and interface label font. |
| `--ap-font-eyebrow` | `var(--font-mono)` | `font-mono`, `font-eyebrow`, `font-ap-eyebrow` | Eyebrow / kicker font. |
| `--ap-font-number` | `var(--font-mono)` | `font-number`, `font-ap-number` | Numeric / tabular data font. |
| `--ap-font-blockquote` | `var(--font-blockquote)` | `font-blockquote` | Editorial pull-quote / script face. |
| `--ap-font-emoji` | `var(--font-emoji)` | `font-emoji` | Emoji font stack. |
| `--ap-font-accent` | `var(--font-accent)` | `font-accent` | Specialty brand accent face. |

### Fluid UI Scale, Modular Headings & Role Styling
| Token / Attribute | Mapping / Formula | Tailwind Utilities | Purpose |
| :--- | :--- | :--- | :--- |
| `--text-size-xxs` .. `--text-size-xl` | `clamp(..., var(--body-base-size) */ var(--body-ratio)^n, ...)` | `text-xxs` .. `text-xl` | Fluid UI text scale derived from `--body-base-size` and `--body-ratio`. |
| `--ap-button-font-ratio`, `--ap-button-font-size-xs` .. `xl` | `calc(var(--text-xs..xl) * var(--ap-button-font-ratio))` | — | Button font sizes consuming Tailwind `--text-*` directly (`utilities.css` `.btn*`). |
| `--ap-pill-font-ratio`, `--ap-pill-font-size-xs` .. `lg` | `calc(var(--text-xxs..base) * var(--ap-pill-font-ratio))` | — | Pill font sizes consuming Tailwind `--text-*` directly (`utilities.css` `.pill-*`). |
| `--ap-input-font-ratio`, `--ap-input-font-size-xs` .. `xl` | `calc(var(--text-xs..xl) * var(--ap-input-font-ratio))` | — | Input font sizes consuming Tailwind `--text-*` directly (`utilities.css` `.checkout-field`). |
| `--ap-heading-font-size-xs` .. `xl` | `clamp(..., base * ratio^n * zoom, ...)` | `text-ap-h-xs` .. `text-ap-h-xl` | Responsive, zoom-aware modular heading steps. |
| `--ap-body-font-size` | `var(--body-base-size)` | `text-ap-body` | Base editorial/body font size. |
| `--ap-eyebrow-min-size` | `0.75rem` | — | Hard legibility floor for eyebrows (`max(min, headline / 2)`). |
| `--ap-<role>-weight` | `400` \| `600` \| `700` | — | Driven by `data-<role>-weight="normal\|semibold\|bold"` on `:root` or preview container (`eyebrow`, `headline`, `subhead`, `body`). |
| `--ap-<role>-case` | `lowercase` \| `none` \| `uppercase` | — | Driven by `data-<role>-case="lower\|normal\|title\|upper"` (`eyebrow`, `headline`, `subhead`, `body`, `button`; `--ap-button-case` defaults to `uppercase` and applies universally inside `btn*` utilities). |
| `--ap-tracking-tighter` .. `widest` | `calc(var(--tracking-normal) +/- offset)` | `tracking-tighter` .. `tracking-widest` | Letter-spacing scale derived from `--tracking-normal`. |



Tailwind Size Tokens by Component - Use Granulal Token in Components

| Token	      | TW 4 Class 	| Buttons		 		| Pills				  | Inputs    		 	 | Cards	 	  	  | 
| :--- 		  | :--- 		| :--- 	   		  		| :--- 		 		  | :--- 	   		   	 | :--- 	   		  |	
| --radius-xs |  rounded-xs	| --ap-button-radius-xs | --ap-pill-radius-xs | --ap-input-radius-xs |--ap-card-radius-xs | 
| --radius-sm |  rounded-sm	| --ap-button-radius-sm | --ap-pill-radius-sm | --ap-input-radius-sm |--ap-card-radius-sm | 
| --radius	  |  rounded 	| --ap-button-radius	| --ap-pill-radius	  | --ap-input-radius	 |--ap-card-radius-xs | 
| --radius-md |  rounded-md	| --ap-button-radius-md | --ap-pill-radius-md | --ap-input-radius-md |--ap-card-radius-md |
| --radius-lg |  rounded-lg	| --ap-button-radius-lg | --ap-pill-radius-lg | --ap-input-radius-lg |--ap-card-radius-lg |
| --radius-xl |  rounded-xl	| --ap-button-radius-xl | --ap-pill-radius-xl | --ap-input-radius-xl |--ap-card-radius-xl |
| --rounded   |  rounded-xl	| --ap-button-rounded 	| --ap-pill-rounded   | --ap-input-rounded   |   			      |


```
--ap-[COMPONENT]-radius-xs: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius-sm: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius: 	max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius-md: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius-lg: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius-xl: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));
--ap-[COMPONENT]-radius-xs: max(0px, calc(var(--radius-xs) * var(--ratio-[COMPONENT], 1)));

```


## 4. Radii, Elevation (Shadows), Buttons, Controls & Surface Tokens

### Derived Radii (`theme-calculations.css` & `utilities.css`)
| Token Group | Formula | Tailwind Utilities (`@theme inline`) | Purpose |
| :--- | :--- | :--- | :--- |
| `--ap-card-radius-xs` .. `xl` (incl. `--ap-card-radius`) | `max(0px, calc(var(--radius-*) * var(--ratio-card, 1)))` | `rounded-card-xs` .. `rounded-card-xl`, `rounded-card`, `rounded-card-media` | Card container & media radii. |
| `--ap-button-radius-xs` .. `xl` (incl. `--ap-button-radius`) | `max(0px, calc(var(--radius-*) * var(--ratio-button, 1)))` | `rounded-control-xs` .. `rounded-control-xl`, `rounded-control` | Button & control corner radii. |
| `--ap-pill-radius-xs` .. `xl` (incl. `--ap-pill-radius`) | `max(0px, calc(var(--radius-*) * var(--ratio-pill, 999)))` | `rounded-pill-xs` .. `rounded-pill-xl`, `rounded-pill` | Pill & badge radii (defaults to full pill; scales to `--radius-*` when `--ratio-pill: 1`). |
| `--ap-input-radius-xs` .. `xl` (incl. `--ap-input-radius`) | `max(0px, calc(var(--radius-*) * var(--ratio-input, 1)))` | `rounded-input-xs` .. `rounded-input-xl`, `rounded-input` | Input, select, and textarea corner radii. |
| Base & Structural Radii | Mapped from `--radius-xs`..`4xl` | `rounded-xs`..`rounded-4xl`, `rounded-panel-*`, `rounded-modal-*`, `rounded-hairline` (`2px`), `rounded-field` (`5px`), `rounded-xl2` (`1rem`) | Standard Tailwind, panel, modal, and fixed micro-radii. |


### Derived Shadow Ladder (`theme-calculations.css`)
| Application Token | Tailwind Utility | Formula Basis |
| :--- | :--- | :--- |
| `--ap-shadow-2xs`, `--ap-shadow-xs` | `shadow-2xs`, `shadow-xs` | Single ambient layer scaled from `--shadow-distance` (`0.5×`) & `--shadow-blur` (`0.25×` / `0.5×`). |
| `--ap-shadow-sm`, `--ap-shadow`, `--ap-shadow-md`, `--ap-shadow-lg`, `--ap-shadow-xl` | `shadow-sm`, `shadow`, `shadow-md`, `shadow-lg`, `shadow-xl` | Dual key + ambient layers (`oklch(from var(--shadow-color) ...)`) scaling cleanly from `--shadow-distance` & `--shadow-blur` (setting `--shadow-blur: 0px` produces hard-offset shadows). |
| `--ap-shadow-2xl`, `--ap-shadow-card`, `--ap-shadow-float` | `shadow-2xl`, `shadow-card`, `shadow-float` | Deep overlay, card, and floating elevation layers. |

### Buttons — Colors & States (`theme-calculations.css` & `utilities.css`)
| Property | Primary | Secondary | Accent | Destructive | Outline | Disabled |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Background** | `--ap-button-primary` | `--ap-button-secondary` | `--ap-button-accent` | `--ap-button-destructive` | `--ap-button-outline` | `--ap-button-disabled` |
| **Foreground** | `--ap-button-primary-foreground` | `--ap-button-secondary-foreground` | `--ap-button-accent-foreground` | `--ap-button-destructive-foreground` | `--ap-button-outline-foreground` | `--ap-button-disabled-foreground` |
| **Hover (OKLCH)** | `--ap-button-primary-hover` | `--ap-button-secondary-hover` | `--ap-button-accent-hover` | `--ap-button-destructive-hover` | `--ap-button-outline-hover` | — |
| **Border** | — | — | — | — | `--ap-button-outline-border` | — |

- **Tailwind Button Color Aliases (`utilities.css`):** `--color-button-primary`, `--color-button-primary-foreground`, `--color-button-primary-hover`, `--color-button-secondary`, `--color-button-secondary-foreground`, `--color-button-secondary-hover`.
- **Control Engine (`utilities.css`):**
  - Border widths: `.btn*` utilities consume `--ap-button-border-width` / `--ap-button-border-width-lg` directly.
  - Border intent override: `--selected-control-border` (set by `control-border-background` / `foreground` / `faded`, falls back to `--_ctrl-bg`).
  - Per-variant `:focus-visible` ring contract: `control-filled` → `*-800`, `control-outline` / `control-pill-outline` → `*-300`, `control-translucent` → `*-100`, `control-transparent` → `*-500/50%` (private `--_ctrl-*` vars never shadow global `--border` / `--muted`).
  - Legacy `focus-*` utilities (`--button-bg`, `--button-fg`, `--icon-bg`, `--icon-fg`, `--invert-bg`, `--invert-fg`) are flagged `TODO` pending usage audit.

 
| Variant 		  | Background 				  | Foreground   						 | Hover (OKLCH) 				   | Border 			             |
| --- 			  | --- 					  | --- 						         | --- 						       | --- 						     |
| **Primary** 	  | `--ap-button-primary`     | `--ap-button-primary-foreground`     | `--ap-button-primary-hover`     | `--ap-button-primary-border`    |
| **Secondary**   | `--ap-button-secondary`   | `--ap-button-secondary-foreground`.  | `--ap-button-secondary-hover`   | `--ap-button-secondary-border`  |
| **Accent** 	  | `--ap-button-accent`      | `--ap-button-accent-foreground`.     | `--ap-button-accent-hover`      | `--ap-button-accent-border`     |    
| **Destructive** | `--ap-button-destructive` | `--ap-button-destructive-foreground` | `--ap-button-destructive-hover` | `--ap-button-destructive-border`|
| **Outline**     | `--ap-button-outline`     | `--ap-button-outline-foreground`     | `--ap-button-outline-hover`     | `--ap-button-outline-border`    |
| **Disabled** 	  | `--ap-button-disabled`    | `--ap-button-disabled-foreground`    | 								   | `--ap-button-disabled-border`   |  
 
 
 
 
 

### Padding (`card`, `button`, `pill`, `input` × `ptb` / `plr`), Borders & Layout (`theme-calculations.css`)
| Application Token | Mapping / Formula | Purpose |
| :--- | :--- | :--- |
| `--ap-card-ptb`, `--ap-card-plr` | `calc(var(--spacing) * var(--density) * 8 * var(--ratio-card-ptb/plr))` | Card top/bottom (`ptb`) and left/right (`plr`) padding (`--ap-card-padding` shorthand). |
| `--ap-card-ptb-compact`, `--ap-card-plr-compact` | `calc(var(--spacing) * var(--density) * 3 * var(--ratio-card-ptb/plr))` | Compact card `ptb` / `plr` padding (`--ap-card-padding-compact` shorthand). |
| `--ap-button-ptb-xs` .. `xl`, `--ap-button-plr-xs` .. `xl` | `calc(var(--_ctrl-unit) * step * var(--ratio-button-ptb/plr))` | Tailwind-scale button `ptb` / `plr` padding ladder (`2/3`, `2.5/3.5`, `2.5/4`, `3/4`, `3.5/5`, `4/6`) consumed by `.btn` / `.btn-xs..xl`. |
| `--ap-pill-ptb-xs` .. `lg`, `--ap-pill-plr-xs` .. `lg` | `calc(var(--_ctrl-unit) * step * var(--ratio-pill-ptb/plr))` | Tailwind-scale pill `ptb` / `plr` padding ladder (`0.5/2`, `1/2.5`, `1.5/3.5`, `2/4`) consumed by `.pill-xs..lg`. |
| `--ap-input-ptb`, `--ap-input-plr` | `calc(var(--_space-unit) * 2/3 * var(--ratio-input-ptb/plr))` | Input `ptb` / `plr` padding (`--ap-input-padding` shorthand, `--ap-control-py`). |
| `--ap-card-border-width`, `--ap-input-border-width`, `--ap-button-border-width`, `--ap-button-border-width-lg` | `calc(var(--border-width) * var(--ratio-*-border))` | Derived surface border widths (consumed directly by `.btn*` and `.checkout-field` in `utilities.css`). |
| `--ap-control-height` | `calc(var(--spacing) * var(--density) * 10)` | Target height for inputs, selects, toggles, and aligned toolbars. |
| `--ap-form-label-gap`, `--ap-form-row-gap`, `--ap-form-column-gap` | `calc(var(--spacing) * var(--density) * 2 / 6)` | Form spacing rhythm. |
| `--ap-border` | `var(--border)` | Standard section and card border color. |
| `--ap-section-gap`, `--ap-section-major-gap` | `calc(var(--spacing) * var(--density) * 6 / 18)` | Intra-section and major section spacing. |
| `--ap-secondary-surface` | `var(--background)` | Secondary surface fill. |
| `--ap-secondary-ink` | `var(--foreground)` | Foreground ink on secondary surfaces. |
| `--ap-secondary-hover-strength` | `10%` | Secondary surface hover strength. |
| `--ap-list-hover-multiplier` | `2` | List-item hover multiplier. |
| `--ap-muted` / `--ap-muted-foreground` | `var(--muted-foreground)` | Muted secondary/helper text. |

---

## 5. Animation & Motion Tokens (`keyframes.css`)

| Token | Default / Mapping | Purpose |
| :--- | :--- | :--- |
| `--animation-delay` | `0s` | Delay knob for `animate-fade-in` and `animate-fade-up`. |
| `--animate-spin` | `spin 1s linear infinite` | Spinner rotation (`animate-spin`). |
| `--animate-fade-in` | `fade-in 1s var(--animation-delay, 0s) ease forwards` | Entrance fade (`animate-fade-in`). |
| `--animate-fade-up` | `fade-up 1s var(--animation-delay, 0s) ease forwards` | Upward entrance fade (`animate-fade-up`). |
| `--animate-marquee` | `marquee var(--duration, 20s) infinite linear` | Horizontal marquee (`--duration` default `20s`, `--gap` default `1rem`). |
| `--animate-marquee-vertical` | `marquee-vertical var(--duration, 20s) linear infinite` | Vertical marquee (`--duration` default `20s`, `--gap` default `1rem`). |
| `--animate-shimmer` | `shimmer 8s infinite` | Shimmer sweep (`--shimmer-width` default `100px`). |

*(All animations and transitions are safeguarded by a global `@media (prefers-reduced-motion: reduce)` rule in `keyframes.css`.)*

---

## 6. Banned Legacy Migration Tokens (Do Not Use)

Archived Fumadocs migration tokens must **never** appear in new or refactored code:
- `--ap-action-primary` -> use `--ap-button-primary`
- `--ap-action-primary-text` -> use `--ap-button-primary-foreground`
- `--ap-action-emphasis` -> use `--ap-button-accent`
- `--ap-action-emphasis-text` -> use `--ap-button-accent-foreground`
- `--ap-bg-surface` / `--ap-bg-surface-subtle` / `--ap-bg-surface-dark` -> use `--ap-secondary-surface`, `--background`, or `--muted`
- `--ap-border-subtle` -> use `--ap-border`
- `--ap-focus` -> use `--ring`
- `--ap-radius-md` / `--ap-radius-lg` / `--ap-radius-full` -> use `--ap-card-radius*`, `--ap-button-radius*`, base `--radius-*`, or Tailwind `rounded-full` for pills
- `--ap-text-primary` / `--ap-text-secondary` / `--ap-text-muted` / `--ap-text-inverse` -> use `--foreground` or `--ap-muted-foreground`
- `--ap-status-*` / `--ap-overlay-backdrop` -> require explicit design tokens; do not resurrect legacy names
