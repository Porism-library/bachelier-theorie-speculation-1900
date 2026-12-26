# Notes: ch2, Les opérations de bourse (printed pages 6–15, PDF 14–23)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, the book's conventions.md, survey.yml,
  and ch1's file, notes and review (for the book's practice: nbsp before a printed space
  and colon, page comments, boundary comments).
- Pass 1: read every page image (PDF 14–23) beside `./scan pagetext 14 23`; wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx`. Prose from the OCR, checked line by line against
  the page images; zooms of the formulas (PDF 17), the money amounts and footnote (PDF 19),
  the set-off list (PDF 21) and the E₁ passage (PDF 22). Figures cropped with `./scan crop`
  (`assets/ch2-figure-1` … `-4`); Figs. 1 and 3 re-cropped once to leave out the
  descender of the "Fig. N." label.
- Pass 3: `./scan validate` is clean; every reference has its target. (The first run gave
  four warnings for the Unicode degree sign; replaced by `<degree/>`.)

## Structure

- 18 bold run-in heads ("Opérations de bourse. —" … "Options. —"), each a titled
  `paragraphs` with an id `ch2-…`; titles without the final period (PreTeXt adds it; the
  em dash after the head is lost, which is typographic).
- PDF 15: a wider space before "Le jour du détachement du coupon…" with no head; kept in
  the "Reports" paragraphs, with a comment.
- 3 footnotes (PDF 14, 16, 19), each `fn` at its mark.
- 4 figures, Fig. 1–4 → Figures 2.1–2.4 (chapter-prefixed, as for every book). Each has an
  empty `caption` (the original prints only the label "Fig. N.") and a `description`.
  The reference "(*fig.* 1)" on PDF 16 is an `xref` to `ch2-figure-1` (PreTeXt prints
  "Figure 2.1"). Fig. 3 is printed in the middle of a paragraph (between "donne pour" and
  "bénéfice x", PDF 18); it is placed after that paragraph. Fig. 3 carries two specks of
  the print (above the line, and beside A), left in the crop.
- Displays: PDF 17 has three (`1/n(25n/30 − C) = 1/(6n)(5n − 6C).`, `b = 1/(6n)(5n − 6C).`,
  `b = 0ᶜ,264.`); the file has three `md`. No other page has a formula display. The
  three-line set-off "Achat d'une unité /1fr, …" on PDF 21 is words, set as a two-column
  `tabular`.

## Boundaries

- Starts at the heading "LES OPÉRATIONS DE BOURSE." on PDF 14, below the short rule
  that ends ch1. Ends with "…du même ordre de multiplicité." on PDF 23, before ch3's heading.
- Running heads, page numbers, the signature mark "B." and "2" at the foot of PDF 17,
  "Digitized by Google", and the sideways noise the OCR reports on PDF 22 are left out.

## Judgments for the reviewer

- **Money amounts** (PDF 15–23): francs and centimes set as superscripts after the number
  are written in mathematics, `<m>104^{\mathrm{fr}}{,}15</m>`, `<m>50^{\mathrm{c}}</m>`, the
  premium `<m>/25^{\mathrm{c}}</m>`, the hour `<m>2^{\mathrm{h}}</m>` (PDF 20). The plain
  notation in the footnote of PDF 19, "104,15/50", is printed without superscripts and is
  kept as text.
- **Percent** "3 °/₀" (PDF 19, 21) written "3&#xa0;%" (the old form of the same sign;
  clarity rule), with a comment at the first place. The survey's notation note says
  "kept as printed"; a reviewer may prefer that.
- **Ordinals** "1°, 2°, 3°" (PDF 21) and "45°" (PDF 18) are written with `<degree/>`
  (validation warns on the Unicode character).
- **Points of the figures** (O, A, OA, OBE, FB, …) are upright in print: plain text in
  prose; in mathematics `x = \mathrm{OA}`, `\mathrm{AB} = \mathrm{OA}` (PDF 18). C (PDF 17)
  and E₁ (PDF 22) are written as ordinary math letters `C`, `E_1`, as the conventions say
  for upright capitals in formulas.
- **Spaces before punctuation**: a no-break space before ":" wherever the page prints a
  space (PDF 14, 20, 21 ×3). Before ";" the printer's spacing varies from line to line
  (justified lines); no space is written before any ";", as in ch1.
- **Hyphenated words at line ends**: "au-dessus", "au-dessous", "Au-dessous",
  "l'avant-dernier", "c'est-à-dire", "Proposons-nous" keep their hyphen (the entry prints
  au-dessus/au-dessous and c'est-à-dire hyphenated mid-line); all others joined
  (différences, conserver, jusqu'à, indemnise, immédiatement, indéfiniment, compliquée,
  représente, différentes, monter, correspondants, vendeur, liquidation, compensation,
  hypothèse, irrégulièrement, gagnerait, représenté, l'opération, d'acheter, options,
  opérations).

## Broken letters (kept at their sensible reading, with a comment)

- PDF 18: "ferme." (end of the third paragraph of "Primes"): the e is damaged.
- PDF 19, footnote: "une prime de" is printed with a broken e that looks like "unc".
- PDF 20: "faible" ("Primes pour fin prochain"): the a is damaged.

## OCR errors corrected (the page is right)

"difré-rences", "1l" (il, PDF 14, 15), "movenne", "mème", "deport" (déport, italic),
"Îles reports", "repurtable", "hiquidation", "/g. 1", "tllimitée", "Ja hausse", "reponse",
"fable", "Jar" (/1fr), "r jours" (n jours), "nr — 30" (n − 30), "àa-dire", and the
mangled money amounts throughout (read on the image).

## What looks wrong in the original

Nothing beyond the broken letters above.

## Unreadable

Nothing.

## Renumbered divisions

None (the chapter has no numbered divisions; the run-in heads are unnumbered).

## Conventions to add

- Money: a franc/centime amount printed with a superscript unit is
  `<m>104^{\mathrm{fr}}{,}15</m>`, `<m>50^{\mathrm{c}}</m>`; a premium `<m>/50^{\mathrm{c}}</m>`.
- Percent "°/₀" written "%" (with a no-break space after the number where the page
  prints a space).
- Ordinals "1°" and the degree sign written `1<degree/>`.
- Figures: crop without the "Fig. N." label, empty `<caption/>`, and `xref` to the figure
  for "(*fig.* N)".
- No space written before ";" (the printer's spacing there is not consistent).
