# Notes: ch5, Opérations à prime (printed pages 45–49, PDF 53–57)

## What was done

- Read job.yml, the skill's SKILL.md, scans.md and pitfalls.md, the book's conventions.md,
  survey.yml, and ch2's file and notes (for the book's practice: page comments, run-in heads
  as titled `paragraphs`, money amounts `5^{\mathrm{c}}`, no-break space before ":", bare
  `tabular`).
- Pass 1: read each page image (PDF 53–57) beside `./scan pagetext 53 57`; wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. Prose from the OCR, checked against the page
  images; every display, every table and the paragraphs full of figures read on zooms
  (PDF 53 formula; PDF 54 all three tables, the top paragraph and the formulas; PDF 55 the
  integral and tables; PDF 56 the tables, integral and counts; PDF 57 the table and the
  closing paragraphs).
- Pass 3: `./scan validate`: clean; every reference has its target.

## Boundaries

- Starts at the heading "OPÉRATIONS A PRIME." near the foot of p. 45 (PDF 53); the
  paragraph "Avantage mathématique des opérations fermes" and the italic sentence above it
  belong to ch4. Ends with "… 0,31." on p. 49 (PDF 57), before "OPÉRATIONS COMPLEXES." (ch6).
- Running heads, page numbers, the signature mark "B." / "7" at the foot of PDF 57, and
  "Digitized by Google" left out. The OCR's sideways noise on PDF 54 is not text.

## Structure

- Title "Opérations à prime": the heading is printed in capitals with an unaccented "A";
  written in ordinary case with "à" (as the survey and main.ptx have it), final period left
  to PreTeXt.
- Three bold run-in heads, each a titled `paragraphs`: Écart des primes (PDF 53),
  Probabilité de levée des primes (PDF 55), Probabilité de bénéfice des primes (PDF 56).
- Displays: PDF 53: 1, PDF 54: 2, PDF 55: 1, PDF 56: 1, PDF 57: 0; the file has 5 `md`.
  `b₁ = (365/307) b = 0,31` (PDF 54) is inline in the sentence on the page and stays `<m>`.

## Judgments for the reviewer

- **Tables** (PDF 54–57, nine): each a bare `tabular` (no `table`, which would add a
  "Table 5.n" number and title the original does not print). The italic heading above
  each table ("*Primes dont* 50.", "*Probabilité de levée des primes dont* 25.", …) is the
  first row, a cell spanning the three columns; the words are `em`, the number upright as
  printed. On PDF 54 "Écart coté" stands over a horizontal brace spanning the two columns of
  figures: written as a cell spanning those two columns (the brace itself is not drawn).
  The dot leaders after each row label are left out; the ditto mark "»" under "jours" is
  kept; "A 45 jours" keeps its unaccented capital A (for "À"), as printed. No rules are
  printed, none added.
- **ε, ε₁** in the integrals and the following text (PDF 55, 56): the small open epsilon of
  the conventions, `\varepsilon`.
- **Premium labels** "/50", "/25", "/10" (PDF 56, 57) are printed without the centime
  superscript, so kept as plain text; "5ᶜ" (PDF 54, 56, 57) is `<m>5^{\mathrm{c}}</m>` as in ch2.
- **Numbers in prose** (0,48; 1456; 5,81; 6,12; 7,36 …) are plain text with the decimal
  comma, as printed; numbers inside formulas use `{,}`.
- **Spacing**: no-break space before ":" where the page prints a space (PDF 54, 55 ×2, 56
  ×2). "la raison : Dans les périodes" (PDF 55) keeps its capital D after the colon, as printed.
- **Hyphenated line ends**, all joined (no ambiguous word): quantité, réponse, expliquer,
  mouvementées, plusieurs, proportion.

## Faint or broken marks (kept at their sensible reading)

- PDF 54, `m = 0,81;`: the "=" is almost worn away (OCR "m: 0,81"); read as "=", with a
  comment in the source.
- PDF 54, `a = 5,45`: the "=" is faint and broken; read as "=", comment in the source.
- PDF 56: "dire", "primes" (first lines after the first table) and "primes" in the heading
  of the second "bénéfice" table are printed with broken (dotless-looking) i's; read as i.

## OCR errors corrected (the page is right)

"caleule" (calcule), "1l" (il), "cu" (eu), "Île" (le), "ro"/"1O" (10), "o,5r" (0,51),
"56 dont" (76 dont, PDF 56: the page prints 76 twice), "7, 56" (7,36), "5,81"/"0,31"
garbled formula, table values "52,02" (52,62), "37,58" (37,78), "29,17" (25,17), "18,62" (48,62), "3,89" (32,89), "0,79" (0,75), "0,93" (0,53), "0,6" (0,65),
"RACHELIER" (running head, omitted).

## Looks wrong in the original

Nothing confirmed as a misprint.

## Renumbered divisions

None.

## Conventions to add

- Tables of the thesis without caption or number: bare `tabular`, italic heading as a first
  spanning row, dot leaders dropped, "»" ditto marks kept (PDF 54–57; ch2 also uses a bare
  `tabular`).
- Premium labels "/50" printed without a superscript c: plain text.
