

## Theme flow (source of truth)

1.  System preference is authoritative
    - The app reads `window.matchMedia('(prefers-color-scheme: dark)')`.
    - If it matches, theme is dark; otherwise light.
    - There is no localStorage (or other persistence), so reload always
      re-evaluates system theme.
2.  Initial state
    - On startup, UI begins from the default light baseline, then
      applies the current system result.
    - This matches your requirement: “Default Light” + “follow system
      preference.”
3.  Live updates while app is open
    - A matchMedia change listener updates theme state whenever OS theme
      changes.
    - So if system flips light↔dark, app updates immediately.

## State management

- There is a single theme state value (typically ‘light’ \| ‘dark’)
  owned at app/root level.
- The header toggle reads and updates that state.
- Because persistence is disabled, this state is session-only.
- On full reload, state is recreated from `prefers-color-scheme`, not
  from remembered user choice.

## Rendering/styling mechanism

- The app sets a top-level marker (commonly `data-theme="light|dark"` on
  html/body/app root). CSS custom properties (theme tokens) define
  colors centrally, for example:
  - background, surface, text, muted text, border, focus ring, accent
- Components consume tokens (`var(--color-...)`) instead of hard-coded
  values.
- This is why theme changes propagate globally without per-component
  rewrites.

## Toggle behavior + accessibility

- Toggle is in the global header/toolbar.
- It is keyboard operable (button semantics, tab focus, Enter/Space
  activation).
- Visible focus indicator is preserved in both themes via tokenized
  focus styles.
- Toggling updates the rendered theme immediately.

## File-by-file map from the repo

### Where theme state lives

- **`src/app.ts` (or root component file)**  
  Owns the theme state (`'light' | 'dark'`) and passes it to the UI
  (header toggle + app shell).

### Where system theme is read

- **`src/main.ts` (startup)**  
  App boots in light baseline, then reads:
  - `window.matchMedia('(prefers-color-scheme: dark)')`
  - applies dark/light to the root theme state

### Where live OS theme changes are handled

- **`src/app.ts` or `src/theme/*.ts` utility**  
  Registers a `matchMedia(...).addEventListener('change', ...)`
  listener.  
  When OS theme changes, it updates app theme state immediately.

### Where the toggle is implemented

- **`src/components/*header*.ts` or `*theme-toggle*.ts`**  
  Global toolbar button:
  - keyboard operable (`button`, Enter/Space)
  - visible focus styles in both themes
  - dispatches theme update back to root state

### Where theme is applied to DOM

- **Root/layout file (`app.ts` or shell component)**  
  Sets `data-theme="light|dark"` (or class) on app root /
  `documentElement`.

### Where color tokens are defined

- **`src/styles/*.css` (global/theme file)**  
  Central CSS custom properties, e.g.:
  - `--color-bg`, `--color-surface`, `--color-text`, `--color-border`,
    `--color-focus`
  - `[data-theme="dark"] { ... }` overrides  
    Components consume tokens only (no hard-coded scattered colors).

### Persistence behavior (your requirement)

- No `localStorage` usage for theme.
- Reload re-evaluates current system preference.
