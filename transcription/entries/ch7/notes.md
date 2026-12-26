# Notes: ch7, Probabilité pour qu'un cours soit atteint dans un intervalle de temps donné

Printed pp. 54-70, PDF 62-78. Model: claude-opus-5-5. Skill pdf-to-pretext 21ef988.

## What was done

- Read the skill, its `scans.md`, `pitfalls.md`, `identifiers.md`, the book's
  `conventions.md`, `survey.yml`, and the finished ch2/ch4 for house style (run-in heads as
  titled `paragraphs`, italic principles as `<p><em>…</em></p>`, `&#xa0;` before ":",
  centimes as `28^{\mathrm{c}}`, figure as `<figure>` with an empty caption, cited by `xref`).
- Pass 1: OCR text of PDF 62-78 beside every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the images. Every display zoomed at 300 dpi,
  doubtful marks at 600 dpi (zooms in `zoom/`). Fig. 11 cropped from PDF 74 as
  `assets/ch7-figure-11.{pdf,svg}` (box 214, 188, 264 × 108 pt; crop checked, nothing cut off).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays: 55 in the file, 55 counted on the pages (63: 2; 64: 2; 65: 4; 66: 7; 67: 4;
  68: 1; 69: 6; 70: 5; 71: 4; 72: 2; 74: 4; 75: 7; 76: 2; 77: 5).

Begins at the heading two-thirds down PDF 62 (the ch6 table above it is left out); ends
with the thesis. Left out as well: running heads, page numbers, the signature marks
"B." / "8" (PDF 65) and "B." / "9" (PDF 73), and the printer's imprint at the foot of
PDF 78 (recorded in a comment).

## Unreadable

- **PDF 69**, display f(a) = ∫₀^∞(x − 2x/√π ∫₀^{…} e^{−λ²}dλ)dx: the upper limit of the inner
  integral is broken in the print (a dot over a bar over "2√π" and a damaged final letter).
  Supplied as x/(2√π a), which the next display (f'(a) = 1/(πa²) ∫ x² e^{−x²/(4πa²)} dx)
  forces; `UNREADABLE` comment kept in the source.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 64: "Chacun des écarts ±Δx aura pour probabilité ½," ends with a comma, and the next
  paragraph begins with a capital.
- PDF 65: the italic problem reads "Sur *n* lettres" (600 dpi), where the number of letters is m.
- PDF 65: both exponentials have e^{−n²/(πm)} (600 dpi); the binomial limit gives n²/(2m).
- PDF 66: "atteint à l'époque *dt*".
- PDF 70: ∂P/∂t = x e^{…}/(2πt√t) has no k in the denominator; ∂²P/∂t² has 2πkt√t.
- PDF 73: "la probabilité peur que le cours" (600 dpi); "connaitre" without a circumflex
  followed by "connaître" with one on the next line.
- PDF 75: "connaitre" without a circumflex. (PDF 72 and the "décroît … croît" of PDF 70 have it.)
- PDF 63: in the table, the first column prints "∞" without sign, the second "+∞": kept.

## Faint or broken marks, kept at their sensible reading (comments in the source)

- PDF 68: the m of "simple" in the first italic principle is broken.
- PDF 69: the first "=" of ℰ₁ = Px is broken; PDF 72: the "=" between the two integrals is broken.
- PDF 77: in the first ℰ formula, "=" and "−" are faint and the λ of e^{−λ²} is broken.
- PDF 77: "ℰ = 0,95a": the 5 is worn (the OCR reads "0,9a") but its shape is clear at 600 dpi;
  the a is lighter than its neighbours but has its stem, so it is a, not α.

## Judgments for the reviewer

- **Script E** (ℰ₁ PDF 69, ℰ PDF 77): an ornate script capital E, written `\mathcal{E}`.
  The two occurrences look like the same face; the PDF 77 one is larger.
- **Upright capitals**: P is `\mathrm{P}` (conventions), P₁ `\mathrm{P}_1`. The other upright
  capitals in formulas (A PDF 66, T PDF 72, B₁ H₁ … PDF 65) are ordinary math letters, as
  the skill's French-typography rule says. The letters H and B named as symbols in the
  prose of PDF 65, and the points of Fig. 11 in the prose (ABCEG, DCEG, H, H′, G′E′C′, DKM),
  are plain text, as ch2 does with its points.
- **Inline or display**: "1 − Θ(√6/2) = 0,08" (PDF 71), "P = ½ ou" (PDF 71) and
  "t = 2t₁/3π" (PDF 70) start a line flush left and continue the sentence: kept inline.
- **The italic statement of PDF 66-67** ("La probabilité, pour que le cours x soit atteint …
  a donc pour expression") is run into its display: `<em>` for the words, then the `md`
  in the same paragraph. In the problem of PDF 65 the word "et" and the letters H, B are
  roman inside the italic; the whole sentence is one `<em>`.
- **"(fig. 11)"** (PDF 73) becomes `(<xref ref="ch7-figure-11"/>)`, as ch2 does; PreTeXt
  prints "Figure 7.1".
- **Table of cases** (PDF 63): a `tabular`, its two headings spanning three columns each.
  "1er jour." and "2e jour." have raised "er" and "e" in print; written on the line.
- **The two closing paragraphs** (PDF 78, "Je ne crois pas nécessaire…", "Une dernière
  remarque…") follow extra space but no head; they stay in the last run-in division
  ("Espérance réelle"), which runs to the end of the chapter, as ch4 does with its last head.
- **Space before "?"**: "opération ?" (PDF 73, 78) has a thin space in print; written without it.
  `&#xa0;` before ":" as ch2/ch4.

## Conventions to add

- Script capital E of the espérance (ℰ₁, ℰ, PDF 69, 77): `\mathcal{E}`.
- "(*fig.* N)" in the text: an `xref` to the figure, the printed words dropped (ch2 and ch7 do this).
- Centimes after a number: `28^{\mathrm{c}}` (ch4 and ch7 do this).

## Renumbered divisions

None. Fig. 11 is numbered 7.1 by PreTeXt (chapter-prefixed figure numbering); its printed
label is in the `Original` comment.

## Cross-references

None to other entries: "comme nous l'avons vu" (PDF 67, 76) is verbal, with no label.
