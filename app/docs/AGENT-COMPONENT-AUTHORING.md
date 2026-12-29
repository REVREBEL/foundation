# Agent Guide: Component & Primitive Authoring

Read this document before creating or modifying any file inside `src/primitives/` or `src/components/`. For exact token names, consult `docs/APP-THEME-TOKEN-MAP.md`.

---

## 1. Strict Two-Layer Component Boundary

1. **Primitives (`src/primitives/<name>.tsx`):**
   - Single, self-contained `.tsx` file. **No colocated `.css` files.**
   - **Allowed imports ONLY:** `react` and required external headless/icon libraries (`@radix-ui/react-*`, `@base-ui-components/react`, `lucide-react`).
   - **Forbidden imports (ESLint enforced):** Zero relative imports (`./*`, `../*`) and zero local `@*` aliases (`@primitives`, `@lib`, `@components`, etc.).
   - **No `cn()` helper:** Join classes inline: `[baseClasses, className].filter(Boolean).join(" ")`.
   - Every new primitive **must** be re-exported from `src/primitives/index.ts`.
2. **Composites (`src/components/<name>.tsx`):**
   - Multi-primitive widgets (`data-table`, `calendar`, `combobox`, `sidebar`, `form`, `type-lockup-settings`, etc.).
   - May import primitives via `@primitives` and shared helpers/tokens via `@lib/*`.

---

## 2. Applying `--ap-*` Tokens in Components

Never hardcode hex values, pixel radii, or font stacks. Bind directly to tokens from `docs/APP-THEME-TOKEN-MAP.md`:

- **Colors & Hover States:**
  ```tsx
  const primaryBtn =
    "bg-[var(--ap-button-primary)] text-[var(--ap-button-primary-foreground)] hover:bg-[var(--ap-button-primary-hover)]";
  const secondaryBtn =
    "bg-[var(--ap-button-secondary)] text-[var(--ap-button-secondary-foreground)] hover:bg-[var(--ap-button-secondary-hover)]";
  ```
- **Dimensions, Borders & Fonts:**
  ```tsx
  const controlBase =
    "min-h-[var(--ap-control-height)] px-[var(--ap-input-padding)] py-[var(--ap-control-py)] rounded-[var(--ap-input-radius)] border-[length:var(--ap-input-border-width)] border-[var(--ap-border)] font-ap-body";
  ```
- **State Variants:** Use HTML/ARIA/data attributes (`hover:`, `focus-visible:`, `disabled:`, `aria-[invalid=true]:`, `data-[state=open]:`, `data-[variant=...]:`).

---

## 3. Self-Contained Form Primitives

Form controls in `src/primitives/` (`input.tsx`, `textarea.tsx`, `native-select.tsx`) cannot import a separate `Label` primitive. They must accept optional `label`, `description`, and `error` props and wire accessibility via `React.useId()`:

- Connect `<label htmlFor={id}>` using `font-ap-label` and `gap-[var(--ap-form-label-gap)]`.
- Set `aria-invalid={Boolean(error) || undefined}` and `aria-describedby` pointing to description/error element IDs.

---

## 4. Typography Primitives & Editorial Title Case

Do **not** wrap ordinary UI copy (`p`, `span`, table cells, buttons) in lockup markup. Reserve lockups for headings, kickers, and section titles.

1. **CSS Lockup Contract:** `TypeLockup` (`src/primitives/type-lockup.tsx` or `src/components/type-lockup.tsx`) renders `.type-lockup` with `data-size="xs|sm|base|md|lg|xl"` and `data-subhead-step="1|2"`, and child slots tagged with `data-role="eyebrow"`, `data-role="headline"`, and `data-role="subhead"`.
   - CSS in `theme-calculations.css` automatically guarantees subheadings are 1–2 steps smaller than the headline and eyebrows are `<= headline / 2` with a `0.75rem` floor.
2. **Weight & Case:**
   - CSS handles `lower` (`lowercase`), `normal` (`none`), and `upper` (`uppercase`) via `data-<role>-case` attributes.
   - **Title Case (`case === "title"`):** Never use Tailwind `capitalize` / CSS `text-transform: capitalize` for editorial Title Case. Format the string with `toTitleCase()` (preserving all-caps acronyms like `API`/`CSS` and keeping minor conjunctions/prepositions lowercase except at first/last word). If implemented inside a `src/primitives/` file, keep the 12-line `toTitleCase` helper inline inside that primitive file so the zero-local-import rule remains unbroken; otherwise place shared token maps and hooks in `src/lib/typography/`.