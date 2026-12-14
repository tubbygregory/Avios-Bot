# Aviosmaxxing front-end design rules

Apply these checks to interface changes before release. Run `npm run check` and `npm test` from the checkout. The [README](README.md) describes the consent, advertising and privacy requirements that the design must support.

1. Align nearby headings, labels, rows and actions on shared edges.
2. Give public pages a title, description, canonical URL and social preview with descriptive image alt text. Keep questions, saved reward settings and AI responses out of social previews.
3. Use native CSS animation or frame-synchronised movement. Aim for at least 24 frames per second and honour reduced motion.
4. Keep shades in each palette family on the same hue and distinguish colours that carry status meaning.
5. Keep action labels on one line where they fit. Let action groups reflow and let descriptions and citations wrap.
6. Ease gradient opacity stops so fades end smoothly.
7. Use slashed zero glyphs where `0` and `O` can be confused in code or machine-readable values.
8. Fade overlapping visuals through a shared layer so internal overlaps stay consistent.
9. Extend the selected background or border around aligned content so icons and labels stay in place.
10. Reuse existing theme tokens, controls, spacing and typography. Check light, dark, high contrast and forced colours.
11. Keep visible keyboard focus in the composer, dialogs, navigation and any scrollable panel.
12. Fit controls and content at 320 CSS pixels and with enlarged text. Wrap long provider URLs and keep units and amounts legible.
13. Keep small text readable with sufficient size, weight and contrast.
14. State urgent conditions and the next action in words. Use icons and colour as reinforcement.
15. Use `svh` with a fallback for full-screen browser layouts. Account for installed-device safe areas and keep the composer reachable with the software keyboard open.
16. Tint shadows to suit the coloured surface around the element.
17. Hang opening quotation marks outside the text edge where display quotations are used.
