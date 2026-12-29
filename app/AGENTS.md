# AGENTS.md — Front-End UI & Repository Orchestration

This is the primary entrypoint for AI coding agents working on Front-End UI, pages, and features. Follow this routing contract strictly to maintain multi-tenant theming and primitive isolation.

---

## 1. Documentation & Styling Architecture (Where Everything Lives)

Each layer has a single source of truth—never mix responsibilities across them:

1. **Token Dictionary (`docs/APP-THEME-TOKEN-MAP.md`):** Canonical list of all base tenant tokens, `--ap-*` application tokens, typography scale variables, and banned legacy tokens.
2. **Component Authoring Rules (`docs/AGENT-COMPONENT-AUTHORING.md`):** Mandatory rules for creating or editing files in `src/primitives/` (zero local imports) and `src/components/`.
3. **Base Theme Inputs (`src/styles/theme-base.css` & `src/lib/theme-css.ts`):** Raw `:root` and `.dark` tenant variables ONLY. `serializeSysThemeCss` emits only these raw base inputs.
4. **Theme Calculations (`src/styles/theme-calculations.css`):** Immutable `calc()`, `clamp()`, `color-mix()`, `.type-lockup` guardrails, and `@theme` mappings. Never put tenant hex overrides here.

---

## 2. Path Aliases & Layer Classification

Always import using standardized `@*` aliases (`@primitives`, `@components`, `@lib`, `@hooks`, `@styles`, `@types`, `@api`, `@data`, `@icons`)—never deep relative paths across directories.

| Tier | Location | When to Use | Examples |
| :--- | :--- | :--- | :--- |
| **Tier 1 & 2 — Primitives** | `src/primitives/` | Atomic controls & standalone headless overlays (zero local imports). | `button`, `input`, `card`, `badge`, `dialog`, `select`, `tabs`, `tooltip`, `sheet`, `table` |
| **Tier 3 — Composites** | `src/components/` | Multi-primitive compositions & complex domain widgets. | `data-table`, `calendar`, `date-picker`, `combobox`, `command`, `sidebar`, `form`, `typography-settings` |
| **Screens & Features** | App routes / views | Assemble layouts exclusively from `@primitives` and `@components`. | Dashboard pages, settings drawers, tenant editors |

---

## 3. Building Front-End Screens & Layouts

When implementing or updating pages and feature UI:

1. **Compose, Don't Reinvent:** Import interactive controls (`Button`, `Input`, `Card`, `Select`, `Dialog`) from `@primitives` and complex widgets from `@components`. Do not write ad-hoc `<button className="bg-black ...">` elements in feature views.
2. **Use Tokenized Spacing & Surfaces:**
   - Separate major page areas with `gap-[var(--ap-section-major-gap)]` and intra-section blocks with `gap-[var(--ap-section-gap)]`.
   - Use `p-[var(--ap-card-padding)]` (or `--ap-card-padding-compact`), `rounded-[var(--ap-card-radius)]`, and `border-[var(--ap-border)]` for surface containers.
3. **Typography & Lockups:**
   - Use `TypeLockup` (or `.type-lockup` primitives) for page heroes, section headers, and card headers that pair an eyebrow, headline, and/or subheading so user scale, ratio, weight, and case settings apply automatically.
   - Leave standard body copy, table cells, badges, and helper text on normal Tailwind utilities (`font-ap-body`, `text-ap-body`, `text-sm`, `text-[var(--ap-muted-foreground)]`).
   - Keep `useTypographyPrefs` (which sets `data-heading-base`, `data-heading-scale`, `data-<role>-weight`, `data-<role>-case`, and `--heading-zoom`) mounted at the app shell or preview container boundary—never inside individual leaf components.
4. **Multi-Tenant & Dark Mode Safety:** Never hardcode brand colors, radii, or font families in views. Every surface and interactive state must resolve cleanly when `:root` or `.dark` tenant variables change at runtime.

---

## 4. Pre-Completion Verification Checklist

Before concluding any UI task, run and verify:
- [ ] **Primitive isolation:** No file in `src/primitives/` imports local `@*` aliases, relative siblings, or `cn()`, and `src/primitives/index.ts` exports any new primitive.
- [ ] **Token hygiene:** Zero hardcoded tenant colors/fonts and zero banned legacy tokens (checked against `docs/APP-THEME-TOKEN-MAP.md`).
- [ ] **Theme serialization safety:** Any updates to `serializeSysThemeCss` (`src/lib/theme-css.ts`) emit raw base inputs only and do not overwrite computed `--ap-*` formulas from `theme-calculations.css`.
- [ ] **Static checks:** ESLint (`no-restricted-imports`) and TypeScript (`tsc --noEmit`) pass with zero errors.