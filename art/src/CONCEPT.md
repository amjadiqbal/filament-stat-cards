# Art concept: Stat Cards

- **Job:** richer stat cards for Filament's stats overview widget: progress bars, icon tiles, colours, trends,
  badges and bar charts.
- **Concept family:** data as typography. A Swiss data poster made of the README's own demo stats: Revenue
  $48,200 set at 560 px with its real progress bar (80% of the $60k target, ↗ 12.4% increase), and a column of
  Refunds 31 (↘ 22.5% decrease, with the README's bar chart 4·9·6·12·8·14), New signups 1,204 since Monday,
  and Uptime 99.98% (↗ 0.07% increase), from the screenshot's demo widget.
- **Design philosophy ("Numbers First"):** the figure is the picture. One flat colour field, one ink, condensed
  numerals at poster size, hairline rules, print registration marks; no cards, no shadows, no gradients.
- **Icon:** a condensed percent sign built from two stadium rings and a slash, over a progress bar at 80%.
- **Type:** Saira Extra Condensed (OFL; Black, Bold, Medium) for everything; JetBrains Mono (OFL) for the
  install line and maker's mark. Font files and licences in `fonts/`.
- **Palette:** lime #C8F169 and ink #151A1E (dark banner swaps them). Flat, two colours. Brown scan 0.
- **Human touch:** registration marks in opposite corners like a proof sheet, and the figure dominates the frame
  rather than being balanced against a title.
- **Rebuild:** `zsh art/src/render.sh` (set PLAYWRIGHT_CORE to any playwright-core install).
