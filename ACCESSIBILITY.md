# Accessibility

Documentation, figures and the portfolio site should be usable by people who
rely on screen readers, who see colour differently, or who read at high zoom.
Every contribution that touches docs or figures is checked against this list.

## Documentation

- Give every image meaningful alt text. Say what the figure shows and the
  main takeaway (for example "Line plot: APR reaches zero constraint violations
  by iteration 2 while the static QUBO stays at 3 to 4"), not just its title or
  file name. Purely decorative images use empty alt text (`alt=""`).
- Keep headings hierarchical: one `#` title per file, then `##`, `###` in
  order, with no skipped levels.
- Use descriptive link text ("see the evidence ledger"), not "click here".
- Put numbers in Markdown tables rather than in screenshots of tables, so they
  can be read aloud, searched and copied.
- Write out acronyms on first use and keep sentences short.

## Figures

- Use a colour-blind-safe palette (for example Okabe-Ito, viridis or cividis).
  Avoid red/green as the only distinction between series.
- Never carry information by colour alone. Pair colour with line style
  (solid, dashed, dotted), marker shape or a direct label.
- Use readable font sizes: at least 10 pt at the size the figure is displayed,
  including tick labels and legends.
- Label axes with quantity and unit, and state the evidence label (measured,
  simulation, model or synthetic) in the title or caption.
- Keep enough contrast between lines, fills and the background, and avoid
  legends that cover data.
- Commit the script that draws the figure next to the data, so the figure can
  be regenerated with a different palette without changing any number.

Existing figures that predate this guide are not regenerated just for style;
new and updated figures should follow it.

## Web (portfolio site)

- Target WCAG 2.2 AA: text contrast of at least 4.5:1, visible keyboard
  focus, and every control reachable by keyboard.
- Respect `prefers-reduced-motion` and `prefers-color-scheme`.
- Use semantic HTML (landmarks, headings, lists, tables) before ARIA.

## Reporting a barrier

If something in these repositories or on the site is hard to use with your
setup, open an issue or email
[yagneshkumarkoduru@gmail.com](mailto:yagneshkumarkoduru@gmail.com). Accessibility
problems are treated as bugs.
