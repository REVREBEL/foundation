# Application Theme Token Map

This document is the **single canonical dictionary** of CSS custom properties in the system. No other Markdown document should duplicate full token tables.

## Layer Separation
1. **Editable Base Inputs (`src/styles/theme-base.css` & `serializeSysThemeCss`):** Raw semantic colors, `--radius`, `--spacing`, the four font slots, and baseline typography knobs.
2. **Derived Application Tokens (`src/styles/theme-calculations.css`):** Immutable `--ap-*` aliases, `color-mix()` interactive states, `calc()` spacing dimensions, and modular typography scale math.

---

## 1. Base Theme Inputs (Serialized Per Tenant)

| Category | Tokens | Notes |
| :--- | :--- | :--- |
| **Semantic Colors** | `--background`, `--foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--secondary-foreground`, `--accent`, `--accent-foreground`, `--destructive`, `--destructive-foreground`, `--muted`, `--muted-foreground`, `--border`, `--input`, `--ring` | Emitted for both `:root` and `.dark`. |
| **Spatial Scales** | `--radius`, `--spacing` | Base corner radius and dimensional unit (`calc(var(--spacing) * N)`). |
| **Font Inputs** | `--font-display`, `--font-sans`, `--font-serif`, `--font-mono` | Mapped to application roles in `theme-calculations.css`. |
| **Typography Knobs** | `--heading-base-size`, `--body-base-size`, `--heading-ratio`, `--heading-zoom` | Controlled via `:root` / container `data-*` attributes and user zoom preferences. |

---

## 2. Typography Role & Scale Tokens

### Font Family Roles
| Application Token | Source Mapping | Purpose |
| :--- | :--- | :--- |
| `--ap-font-body` | `var(--font-sans)` | Body copy font. |
| `--ap-font-headline` | `var(--font-display)` | Headline / display font. |
| `--ap-font-subheading` | `var(--font-serif)` | Subheading font. |
| `--ap-font-button` | `var(--font-serif)` | Button label font. |
| `--ap-font-label` | `var(--font-serif)` | Form and interface label font. |
| `--ap-font-eyebrow` | `var(--font-mono)` | Eyebrow / kicker font. |
| `--ap-font-number` | `var(--font-mono)` | Numeric / tabular data font. |

### Modular Scale & Role Styling
| Application Token / Attribute | Mapping / Formula | Purpose |
| :--- | :--- | :--- |
| `--ap-heading-font-size-xs` .. `xl` | `clamp(..., base * ratio^n * zoom, ...)` | Responsive, zoom-aware heading steps (`text-ap-h-xs` .. `text-ap-h-xl`). |
| `--ap-body-font-size` | `var(--body-base-size)` | Base editorial/body font size (`text-ap-body`). |
| `--ap-eyebrow-min-size` | `0.75rem` | Hard legibility floor for eyebrows (`<= headline / 2`). |
| `--ap-<role>-weight` | `400` \| `600` \| `700` | Driven by `data-<role>-weight="normal\|semibold\|bold"` (`eyebrow`, `headline`, `subhead`, `body`). |
| `--ap-<role>-case` | `lowercase` \| `none` \| `uppercase` | Driven by `data-<role>-case="lower\|normal\|title\|upper"`. (`title` sets CSS `none` and formats via JS `toTitleCase`). |

---

## 3. Buttons, Controls & Surface Tokens

### Buttons — Colors & States
| Property | Primary | Secondary | Accent | Destructive | Outline | Disabled |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Background** | `--ap-button-primary` | `--ap-button-secondary` | `--ap-button-accent` | `--ap-button-destructive` | `--ap-button-outline` | `--ap-button-disabled` |
| **Foreground** | `--ap-button-primary-foreground` | `--ap-button-secondary-foreground` | `--ap-button-accent-foreground` | `--ap-button-destructive-foreground` | `--ap-button-outline-foreground` | `--ap-button-disabled-foreground` |
| **Hover** | `--ap-button-primary-hover` | `--ap-button-secondary-hover` | `--ap-button-accent-hover` | `--ap-button-destructive-hover` | `--ap-button-outline-hover` | — |
| **Border** | — | — | — | — | `--ap-button-outline-border` | — |

### Dimensions, Forms & Surfaces
| Application Token | Mapping / Default | Purpose |
| :--- | :--- | :--- |
| `--ap-button-padding` | `calc(var(--spacing) * 4)` | Standard button horizontal/padding scale. |
| `--ap-button-icon-padding` | `calc(var(--spacing) * 2)` | Icon button spacing/padding. |
| `--ap-button-radius` | `var(--radius)` | Button corner radius. |
| `--ap-button-border-width` | `1px` | Button border thickness. |
| `--ap-control-height` | `calc(var(--spacing) * 10)` | Target height for inputs, selects, and toggles. |
| `--ap-control-py` | `calc(var(--spacing) * 2)` | Vertical control padding. |
| `--ap-input-padding` | `calc(var(--spacing) * 3)` | Input horizontal/content padding. |
| `--ap-input-radius` | `var(--radius)` | Input/select/textarea corner radius. |
| `--ap-input-border-width` | `1px` | Input border thickness. |
| `--ap-form-label-gap` | `calc(var(--spacing) * 2)` | Gap between field label and control. |
| `--ap-form-row-gap` | `calc(var(--spacing) * 6)` | Vertical gap between form rows. |
| `--ap-form-column-gap` | `calc(var(--spacing) * 6)` | Horizontal gap between form columns. |
| `--ap-card-padding` | `calc(var(--spacing) * 9)` | Standard card padding. |
| `--ap-card-padding-compact` | `calc(var(--spacing) * 3)` | Compact card padding. |
| `--ap-card-radius` | `var(--radius)` | Card corner radius. |
| `--ap-card-border-width` | `1px` | Card border thickness. |
| `--ap-border` | `var(--border)` | Standard section and card border color. |
| `--ap-section-gap` | `calc(var(--spacing) * 6)` | Standard spacing between section elements. |
| `--ap-section-major-gap` | `calc(var(--spacing) * 18)` | Separation between major page sections. |
| `--ap-secondary-surface` | `var(--background)` | Secondary surface fill. |
| `--ap-secondary-ink` | `var(--foreground)` | Foreground ink on secondary surfaces. |
| `--ap-secondary-hover-strength` | `10%` | Secondary surface hover strength. |
| `--ap-list-hover-multiplier` | `2` | List-item hover multiplier. |
| `--ap-muted` / `--ap-muted-foreground` | `var(--muted-foreground)` | Muted secondary/helper text. |

---

## 4. Banned Legacy Migration Tokens (Do Not Use)

Archived Fumadocs migration tokens must **never** appear in new or refactored code:
- `--ap-action-primary` -> use `--ap-button-primary`
- `--ap-action-primary-text` -> use `--ap-button-primary-foreground`
- `--ap-action-emphasis` -> use `--ap-button-accent`
- `--ap-action-emphasis-text` -> use `--ap-button-accent-foreground`
- `--ap-bg-surface` / `--ap-bg-surface-subtle` / `--ap-bg-surface-dark` -> use `--ap-secondary-surface`, `--background`, or `--muted`
- `--ap-border-subtle` -> use `--ap-border`
- `--ap-focus` -> use `--ring`
- `--ap-radius-md` / `--ap-radius-lg` / `--ap-radius-full` -> use `--ap-card-radius`, `--ap-button-radius`, or Tailwind `rounded-full` for pills
- `--ap-text-primary` / `--ap-text-secondary` / `--ap-text-muted` / `--ap-text-inverse` -> use `--foreground` or `--ap-muted-foreground`
- `--ap-status-*` / `--ap-overlay-backdrop` -> require explicit design tokens; do not resurrect legacy names