---
paths:
  - "views/**/*.hbs"
  - "public/**/*.js"
  - "public/stylesheets/style.css"
---
# Accessibility

- Click handlers go on native `<button>` or `<a href>`; a non-native element that must be clickable needs
  `tabindex="0"`, a role and a keyboard handler. Never use a positive `tabindex`.
  Source: https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Keyboard (checked 2026-12-01)
- Every focusable element shows a visible focus style (`:focus-visible`); Bootstrap 3 removes some outlines, so
  restore them in `style.css`. WCAG 2.4.7. Source: https://www.w3.org/WAI/WCAG22/quickref/ (checked 2026-12-01)
- Every form input has a visible `<label for>` (or instructions) and related controls are grouped (`fieldset` and
  `legend` for star ratings and radio sets). WCAG 3.3.2, 1.3.1. Source: https://www.w3.org/WAI/WCAG22/quickref/ (checked 2026-12-01)
- Images and icon-only controls (Font Awesome `<i>` icons, star ratings) get a text alternative or an accessible
  name; decorative icons get `aria-hidden="true"`. WCAG 1.1.1. Source: https://www.w3.org/WAI/WCAG22/quickref/ (checked 2026-12-01)
- Pointer targets are at least 24×24 CSS px (the A–Z letter filter included). WCAG 2.5.8.
  Source: https://www.w3.org/WAI/WCAG22/quickref/ (checked 2026-12-01)
- Modals: `role="dialog"`, `aria-modal="true"`, a name via `aria-labelledby`; focus moves inside on open, Tab stays
  inside, Escape closes, focus returns to the opener, and a visible close button is in the tab order.
  Source: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/ (checked 2026-12-01)
