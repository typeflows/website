# Design system: Typeflows

The look is "Grotesk on the grid": a heavy, tightly set grotesque on white paper, square corners, and one signal orange that marks actions. It mixes two references: Vercel for the type and the paper, and teenage engineering for the grid, the labels and the orange.

## Sources

| Tokens | Source |
|---|---|
| Colour | Neutrals from Vercel's monochrome paper and ink (white `#ffffff` and ink `#0a0a0a` in light, the reverse in dark). Signal orange (`--color-accent`) from teenage engineering. `--color-accent-ink` is a darker orange in light (and a lighter one in dark), so that orange text passes WCAG AA. |
| Type | Schibsted Grotesk (display and body) and Fragment Mono (code and labels), chosen in round 1 to match Vercel's grotesque and mono. Both are from Google Fonts under the SIL Open Font License 1.1 and are self-hosted in `fonts/` (Latin subset only). Display weight 800 and tracking −0.05em come from the "set heavy and tight" idea. Uppercase mono labels come from teenage engineering. |
| Space and shape | The spacing scale comes from the create-website skill's template. The square corners (2px and 4px) and the absence of shadows come from teenage engineering's grid. |
| Logo and assets | `assets/logo.svg` is the existing Typeflows `{→` mark (`website/static/images/typeflows-logo.png`), redrawn as a one-colour vector. It uses ink in light mode and the light text colour in dark mode. |

## Rules

- **Orange is for action.** `--color-accent` fills primary buttons and the main call to action only. Orange text (links, eyebrows, keywords) uses `--color-accent-ink`. Text on an orange fill uses `--color-accent-text`, which is ink in both themes.
- **One typeface family for words.** Headings use `--font-display` at `--weight-display` with `--tracking-display`. Body text uses `--font-body` at normal weight.
- **Mono for the machine.** Code, commands and file names use `--font-mono`. Small labels (eyebrows, code-panel headers, field tags) use `--font-label` with `--label-case` and `--label-tracking`.
- **Square and flat.** Use `--radius-sm` for controls, `--radius-md` for panels and `--radius-lg` at most. Mark a card or panel with a border, not a shadow.
- **Code on paper.** Code panels use `--color-code-bg`, which in light mode is the same as the surface colour, so the code reads as part of the page. Syntax colour is limited to `--color-code-keyword`, `--color-code-string` and `--color-code-comment`.
- **Contrast.** Every text pair passes WCAG AA in both themes. The lowest pairs are 4.8:1 (light: `--color-accent-ink` on `--color-accent-soft`, and a code comment on the code background).
- **Spacing.** Between sections, use `--space-16` or `--space-24`. Inside a component, use `--space-4` to `--space-6`. Running text stays within `--measure`.

## Change log

- 2026-12-05: First version. The owner picked v3, "Grotesk on the grid", in round 1 of "Which design system does the site use?" (`.wayfinder/typeflows/variants/01-design-system/round-1/`). The other two variations were "Typeset terminal" (Vercel only) and "Industrial catalogue" (teenage engineering only). The owner's reason: "the richest and most vibrant and the sharpest".
