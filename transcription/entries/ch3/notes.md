# Notes: ch3, Les probabilités dans les opérations de bourse (printed pages 15–41, PDF 23–49)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, the book's conventions.md, survey.yml,
  and ch2's file, notes and review (for the book's practice: run-in heads as titled
  `paragraphs`, `<degree/>` ordinals, money as `25^{\mathrm{c}}`, nbsp before a printed
  space and colon, figures with empty caption).
- Pass 1: read every page image (PDF 23–49) beside `./scan pagetext 23 49`; wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx`. Prose from the OCR checked against the page
  images line by line; every formula read from zooms (300–1000 dpi; the zooms are in
  `zoom/`). Figures 5 and 6 cropped with `./scan crop` (`assets/ch3-figure-5`, `-6`) and
  checked against a zoom of the same box.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added to `main.ptx`.

## Structure

- 20 bold run-in heads, each a titled `paragraphs` (list and ids in manifest.md). The em
  dash after each head is typographic and dropped; titles without the final period.
- Italic statements (principles and results) are `<p><em>…</em></p>`. Where the italic
  sentence contains mathematics or a number in upright figures (PDF 30, 38, 45, 48, 49),
  the `em` is split around the `m` or the number, and a display stays outside the `em`.
  The statements on PDF 25–26 ("L'espérance mathématique de l'acheteur au comptant est
  positive.", "Les espérances mathématiques … sont nulles …") are printed upright and kept
  as plain paragraphs.
- One footnote (PDF 25), at its mark after "le titre".
- Two figures, Fig. 5 (PDF 41) and Fig. 6 (PDF 43) → Figures 3.1, 3.2 (chapter-prefixed,
  as in ch2); empty caption, `description`. "(*fig.* 5)" and "la *fig.* 6" are `xref`s
  (PreTeXt prints "Figure 3.1"). Fig. 5 is set after "Exprimons que l'espérance
  mathématique totale est nulle.", where the page has it; Fig. 6 after "…n'en forment
  qu'une." (PDF 43).
- The three-line list "1° Pour les cours compris entre … / 2° » » … / 3° » » …" (PDF 41),
  with ditto marks, is a four-column `tabular` keeping the » marks.
- Displays: 117 `md`, page by page as in manifest.md (count checked against each page).
  Multi-line displays: the integration by parts and the inequality on PDF 35, the pair
  f(t) = … pour t > 0 / f(t) = 0 pour t < 0 (PDF 40), and the two expansions of p_{x∓m}
  (PDF 39), each one `md` with `mrow`s.
- Inline formulas set within the text line stay `m` (e.g. "ou, en posant H = …" on
  PDF 33; "ou, en remplaçant ∫ par ∫ − ∫," on PDF 41; "c'est-à-dire ∫₀^∞ px dx" on PDF 32;
  "a = ∫₀^∞ px dx" on PDF 43).

## Boundaries

- Starts at the heading "LES PROBABILITÉS DANS LES OPÉRATIONS DE BOURSE." half-way down
  PDF 23 (below ch2's "Options" paragraphs). Ends with "La probabilité est 0,42." on
  PDF 49, before the heading "OPÉRATIONS FERMES." (ch4).
- Running heads, page numbers, signature marks ("B." and "3", "4", "5", "6" at the feet of
  PDF 25, 33, 41, 49), "Digitized by Google" and the OCR's sideways noise left out.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

These change the mathematics; a reviewer may want to confirm each.

- **PDF 28**, last display: the bracket in the inner exponent,
  −π(x√(p₁²+p₂²) − p₂²z/√(p₁²+p₂²)), carries no square (the computation needs ( )²).
- **PDF 29**, second display: no sign between −πp₂²z² and πp₂⁴z²/(p₁²+p₂²) in the exponent
  (the previous display, PDF 28, has "+"). Zoomed at 600 dpi: nothing printed there.
- **PDF 33**, last display before "Courbe des probabilités": p = √3/(√π√m) e^{−n²/(πm)}.
  The digit under the radical has the flat-topped shape of this book's 3 (as in "1 + 3α",
  "3α²" on PDF 35), not of its 2 (as in Δx = √2/(2√π) a few lines above). The preceding
  formulas give √2. Transcribed √3 with a comment; **reviewer: please confirm the reading
  of this digit** (zooms `p33d`, `p33f` against `p33e`, `p35a`).
- **PDF 39**, second line of the expansion: "p_{x+m} + p_x + m dp_x/dx" — a "+" where the
  first line has "=" (zoom `p39c`, a clear cross).
- **PDF 42**, item 1°: "compris entre +∞ et m" (the list on PDF 41 has −∞ et m).
- **PDF 43**, "De la formule a = ∫^∞ px dx = k√t": the integral has no lower limit.
- **PDF 44**, series: "2678π³a⁶" (the expansion gives 2688); digits clear on the zoom.
- **PDF 44**, "L'intégrale ∫_a p dx": no upper limit (inline).
- **PDF 48**, p = 1/(2πa) e^{−x/(4πa²)}: the numerator of the exponent is x, not x².
- PDF 38: "(p − dp/dx − p)Δt" and PDF 46: the derivative with "+ [a − f(m)][1 − f'(m)]"
  transcribed exactly; they are the author's notation, not checked further.

## Broken or faint marks (kept at their sensible reading, with a comment)

- PDF 24, italic statement: "donné" printed without its accent ("donne"), and the second
  "ni" without the dot of its i.
- PDF 26: "primes" with a speck over the e ("primès").
- PDF 31: "multiplier" printed with a turned m that looks like a w ("wultiplier"). A turned
  sort is a printer's error; kept as "multiplier" since the letter is the right one
  upside down. Reviewer may prefer it kept as printed.
- PDF 33: the numerator 2 of H = 2/√(2π) √Δt is damaged (looks like "?"); 2 is the only
  reading consistent with the line above. The 1 of "t = 1" is set full height like I.
- PDF 35: the 3s of "1 + 3α" and "3α²" are worn but readable.
- PDF 42: the second sign of the long display prints as a broken double dash ("--"):
  a minus.
- PDF 44: "racine carrée" printed "carree" (accent not visible).
- PDF 48: the comma after "−r" has lost its tail and looks like a full stop
  ("−r. la seconde").

## Judgments for the reviewer

- **y on PDF 26**: "le cours y soit coté" has an upright y, "fonction de *y*" an italic one;
  both written `<m>y</m>`.
- **Upright capitals** A, B, C, H in formulas (PDF 28–33) are ordinary math letters, as in
  ch2's C; in prose "A égale la probabilité…", "A et B ne dépendant que du temps",
  "H désignant une constante" they are plain text, as ch2 writes figure points.
- **Products of integers** "1.2", "1.2.3", "1.3.5…" (PDF 31, 34, 35) are printed with a
  point; written `1\cdot 2`, `1\cdot 3\cdot 5 \dots` (clarity: a bare "1.2" reads as a
  decimal in other locales).
- **Integration variable** printed "dr" in some places on PDF 35 (the curly italic x):
  written dx.
- **Exponent fractions**: e with a fractional exponent (e^{−πH²x²/t} etc.) written
  `e^{-\frac{…}{…}}` as printed.
- **The continued fraction** (PDF 34) written with `\cfrac` and `\dotsb` for the trailing
  "1 + ...".
- **"option-stellage"** (PDF 49) is hyphenated at a line end; written "option stellage"
  (two words, as the next paragraph prints it mid-line), italic.
- **Hyphenated words at line ends**: "ci-dessus" (PDF 28) keeps its hyphen (printed
  mid-line elsewhere); "contre-partie" keeps it (mid-line on PDF 23–24); "c'est-à-dire",
  "dérivons-en" likewise. All others joined (spéculateur, absolument, opinion, positive,
  probabilités, coordonnées, probabilité, multipliée, fonctionnelle, commune, maintenant,
  correspondant, développement, différentes, instabilité, approximativement, etc.).
- **Spaces before ":"**: a no-break space wherever the page prints a space before a colon
  (all colons of this entry); none before ";" (book practice from ch1/ch2).
- **Decimal numbers** in prose are plain text ("1,688", "0,44", "0,394", "0,33", "0,30",
  "0,42"); in formulas `0{,}4769`.

## OCR errors corrected (the page is right)

"1l"/"Il" (il), "s1" (si), "ru" (ni), "1|" (il), "mème", "vrar" (vrai), "Île", "COUrS",
"wultiplier" (see above), "æ"/"z"/"3" for x and z, "£"/"#" for t, "ct" (et), "clle"
(elle), "reussit" (réussit), "(rois" (trois), "opton-" (option-), "BACIIELIER" etc.
(running head, not transcribed), and every formula (read from the image).

## Unreadable

Nothing.

## Renumbered divisions

None (no numbered divisions; the run-in heads are unnumbered).

## Conventions to add

- Products of integers printed with a point ("1.2.3", "1.3.5…(2n−1)") are written with
  `\cdot`: `1\cdot 2\cdot 3`, `1\cdot 3\cdot 5 \dots (2n - 1)`.
- Italic statements containing mathematics or upright numbers: split the `em` around the
  `m` or the number; a display stays outside the `em`.
- Ditto marks "»" in a set-off list are kept, in a `tabular`.
- Integration variable: `p\,dx`, `\, d\lambda` (thin space before the differential).
- Script 𝒫 (`\mathcal{P}`), ϖ (`\varpi`), ε (`\varepsilon`), Θ (`\Theta`) used as the
  conventions say; no new glyph choices were needed beyond these.
