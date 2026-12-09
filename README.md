# Class 12 CBSE Chemistry — Flowcharts & Virtual Lab

A single-file study tool for Class 12 CBSE organic chemistry: identification
flowcharts for organic compounds, plus a drag-and-drop virtual qualitative
analysis lab (bench, reagents, heat sources, unknown-sample quiz) for
practising salt/functional-group analysis without a real lab bench.

Live page: https://saksham-991.github.io/cbse-class12-chemistry-lab/
(or just open `index.html` in any browser — it is fully self-contained).

## What's inside

- **Flowcharts** — decision-chart canvases for identifying organic
  compounds by functional group (screening tests vs confirmatory tests are
  worded carefully: a screening test alone does not prove a group).
- **Virtual lab** — shelf of reagent/sample bottles, a bench with test
  tubes, heat sources (burner, spirit lamp, water/ice baths), litmus
  paper, and a bench log. Drag to move, tap on touch devices.
- **Unknown-sample quiz** — a stock sample with limited portions; identify
  it with tests and answer. Guessing without a confirmatory test is
  scored as a guess, not an analysis.
- **Notes pad** — free-text notes stored in `localStorage` on your device.

## Notes on the code

- One self-contained `index.html` (no build step, no external assets) by
  design, so it can be hosted as-is on GitHub Pages.
- All chemistry data (reagents, samples, test rules) is hardcoded tables
  in the script; nothing is fetched at runtime and no user input is
  rendered as HTML (see the sanitizer in `log()`), with a CSP meta tag as
  a backstop.
- This repo was previously named `for_rough_work`; the rename to
  `cbse-class12-chemistry-lab` keeps the Pages URL honest about what the
  page is.

## License

MIT (see `LICENSE`).
