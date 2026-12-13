# WHP // HOLO-ARCHIVE

An interactive holographic rendition of Dylan Louis Monroe's *World Hierarchy Pyramid* (D.S.M.P.), built from the verified `../inventory.yaml`. For personal study; the artwork is © D.S.M.P. and its downloads are personal-use only and not for resale, so keep this private or attributed.

Open `whp-holo.html` in a browser. It works over file:// as a single file. The source crops in the inspector load `../source/*.jpg`, so keep the folder structure.

## Controls
- Drag to rotate, wheel to zoom, Space toggles spin.
- Press 1–5 (or click a tier or callout) to decrypt a stratum: the tiers above lift away and its nodes orbit as a ring. Press 6 for the apex; Esc returns to the overview.
- Hover a label for a preview; click to pin it. A NODE BRIEF card tethers to the pinned label with a one–two sentence summary (it docks at the bottom when the label is hidden or lives in a side drawer), and the inspector shows the summary, category, edition, placement, trope note and a crop of the original at the node's OCR position.
- Press / to grep. Hits are boxed in magenta and counted per tier; Enter steps through them.
- E cycles editions: union of both, colour v.031523 (©2023), or B&W v.032825/v.050124 (©2024, greyscale; the Fig. B and Fig. C panels show as replaced by stamps).
- A toggles the analysis layer: real entity, tradition, conspiracy lore, and a red ⚠ trope flag.
- The nav's side archives open the Fig. B, C, D and E drawers.

## URL parameters (for screenshots and tests)
`?t=3` freezes the clock · `tier=T3` · `pin=<text>` · `q=<grep>` · `ed=col|bw` · `a=0` · `fig=FIGB,FIGC` · `yaw=0.6` · `selftest=1` (results in `<body data-selftest>`)

## Rebuild data
`python3 build.py` regenerates `data.js` and re-injects it into the HTML between `/*DATA*/` markers. The category and trope tables at the top of `build.py` are a heuristic first pass; edit them to refine the tags. Summaries live in `summaries.json` (exact label → text; use a `TIER|label` key when the same label needs a different summary in another tier). The build prints any node still missing one.

Stats at build time: 658 nodes (APEX 49 · T5 24 · T4 87 · T3 108 · T2 174 · T1 83 · Fig. C 68 · Fig. B 47 · Fig. D 11 · Fig. E 7); 511 nodes have a source-image fix; 21 have trope flags.
