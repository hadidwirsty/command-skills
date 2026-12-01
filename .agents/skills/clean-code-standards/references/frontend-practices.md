## 5. Frontend Engineering Practices

These apply to any component framework — treat framework docs (React/Vue/Svelte APIs) as the syntax layer and these as the behavioral contract every feature UI must satisfy.

**State Management:**
- Local/ephemeral UI state (toggle, input value) → component-local state.
- Cross-component/shared state → a store (Zustand/Pinia/Redux/Context) — don't reach into another component's local state.
- Server data (API responses) is NOT app state — treat it as a cache (see Data Fetching below), not something you manually copy into a store unless you need offline/optimistic behavior.

**Data Fetching & Caching:**
- Use a data-fetching library with built-in caching (React Query/SWR, Vue Query, Apollo) rather than manual `useEffect` + `fetch` + `useState` triplets.
- Every fetch must have three UI states handled explicitly: loading, error, success (and empty, if a list can be empty).
- Mutations should invalidate/refresh only the affected cache keys — not a full page reload.

**Forms & Validation:**
- Validate on the client for UX (immediate feedback) AND on the server for security — client-side validation is never sufficient alone.
- Use a schema validation library (Zod, Yup, Pydantic on the server) so the validation rule is defined once and can be shared/mirrored between client and server contracts.
- Show field-level errors next to the field, not just a generic top-of-form banner.
- Disable submit while a mutation is in-flight; show a pending indicator.

**Accessibility (a11y) — non-negotiable baseline:**
- All interactive elements are reachable and operable via keyboard (tab order, Enter/Space activation).
- All form inputs have an associated `<label>` (or `aria-label`).
- Images have meaningful `alt` text (or `alt=""` if purely decorative).
- Color is never the only signal for state (pair color with an icon/text for error/success/warning).
- Sufficient color contrast (WCAG AA: 4.5:1 for normal text).
- Interactive components (modals, dropdowns, tabs) follow ARIA authoring patterns for focus management.

**Loading / Error / Empty States:**
- Every list/detail view handles four states explicitly: loading (skeleton/spinner), error (retry action + message), empty (helpful message + call-to-action), and populated.
- Never leave a blank screen while data is in flight or when a request fails silently.

**Responsive Design:**
- Design mobile-first; add complexity at larger breakpoints, not the reverse.
- Test at minimum three breakpoints: mobile (~375px), tablet (~768px), desktop (~1280px).
- Avoid fixed pixel widths on containers that hold text or user content — prefer relative units and `max-width`.
