# Notes: ch6, Opérations complexes (printed pp. 49-54, PDF 57-62)

## What was done

- Pass 1: read PDF 57-62 (OCR text beside each page image); manifest in `manifest.md`.
- Pass 2: `source/entries/ch6.ptx`, from the heading "OPÉRATIONS COMPLEXES." (PDF 57) to the
  sentence "Il suffit d'inverser ce Tableau ... à la baisse." (PDF 62), stopping before the ch7
  heading. Prose from the OCR checked against the page; every number and formula read on zooms
  (300 dpi, 600 dpi for the doubtful ones). Page comments for pp. 49-54.
- Structure follows ch2: each bold run-in head is a titled `paragraphs`; Fig. references are
  `xref`s to the figures; ordinals with `<degree/>`; centimes `25^{\mathrm{c}}`; premiums
  ("/25", "12,78/50") as text, as in ch2; prices with a sign as maths with `{,}`.
- Figures 7-10 cropped from the scan (`assets/ch6-figure-7` ... `-10`), each in a `figure` with
  an empty caption (the scan prints only the label "Fig. n." above) and a description.
- Pass 3: `./scan validate`: clean, every reference has its target. No macros added.
- Displays: PDF 58: 2, PDF 59: 1, PDF 60: 1; the file has the same four `md`.

## Looks wrong in the original (kept as printed)

- PDF 61: "au cours de 45,96 ce bénéfice est nul". The maximum (42,09) is at +4,87 and the loss
  is proportional to the rise beyond it, so the arithmetic gives 46,96. The page prints 45,96
  (the 4 is faint, the 5 clear at 600 dpi).
- PDF 59: "∫ p dx = 0,64" is printed with no limits (600 dpi). Kept without limits.

## Worn marks, read at their sensible value (with a comment in the source)

- PDF 60, list: "Vendu à ... 29,87/25": the slash is broken (shows as "29,87 25"); read /25.
- PDF 60, integral: upper limit shows a worn small stroke before ∞, read as +∞ (as in the
  integral on PDF 58); lower limit in small type shows "−12.22" with what looks like a full
  stop, read as the decimal comma, `-12{,}22`.
- PDF 62, table head: the = of "b = 25/30" is broken; "b = 0.26" shows a full-stop-like
  separator in small type, written `0{,}26` (as the conventions' own crop of this place does).

## Judgments for the reviewer

- PDF 58: the sentence "l'achat ferme est représenté par la droite AMB: [Fig. 7] MO = 30b. La
  vente ..." runs across the figure; it is split into two `p`s around the figure (as ch2 does),
  "MO" set upright in maths (`\mathrm{MO}`), as the page's roman capitals.
- The colons: a no-break space before ":" wherever the page spaces it, as in ch2. "AMB:"
  (PDF 58) is printed tight and kept so; "classes:" on PDF 62 also looks tight but is set with
  a no-break space like the book's other colons. A reviewer may want the two treated alike.
- Capitals without accent "A partir" (PDF 60), "A ce moment" (PDF 61): kept as printed.
- "Au delà" (PDF 61) without hyphen: as printed.
- "C" in the PDF 62 table rows ("Achat /25 C vente /10") is printed as a plain capital C (for
  "contre"): kept.
- Ditto marks » kept in the tables of PDF 61 and 62; dot leaders omitted. The horizontal brace
  under "Probabilité moyenne." (PDF 62) is rendered as a header cell spanning three columns.
- The four set-off lists and tables (PDF 60, 61, 61, 62) are bare `tabular`s with no caption,
  as ch2's similar list is; the page prints no titles for them.
- Hyphenated line ends joined: "qua-druples" (PDF 57), "géomé-trique" (PDF 58), "proba-bilité",
  "au-rait", "probabi-lité" (PDF 59), "in-verse" (PDF 59-60).
- Fig. 7 crop: the bottom of the label "Fig. 7." may show at the top edge (it overlaps the top
  of the dashed line AB vertically); Fig. 9's crop starts just under its label.

## Renumbered divisions

None (the run-in heads are unnumbered). Figures Fig. 7-10 are numbered by PreTeXt 6.1-6.4;
printed numbers in the `Original` comments; ids `ch6-figure-7` ... `ch6-figure-10`.

## Conventions to add

- Premium notation "/25", "12,78/50" written as text (not maths), as ch2 does.
- Small-type decimal separators that look like full stops (tables, integral limits) read as
  the decimal comma.

## Unreadable

Nothing.
