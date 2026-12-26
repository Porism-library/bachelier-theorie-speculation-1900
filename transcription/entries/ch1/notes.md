# Notes: ch1, Introduction (printed pages [5]–6, PDF 13–14)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md and the book's conventions.md.
- Pass 1: looked at PDF 13 and 14 and the OCR, wrote `manifest.md`. The entry is seven
  paragraphs of prose: no mathematics, no displays, footnotes, figures, references or
  numbered items.
- Pass 2: wrote `source/entries/ch1.ptx` from the OCR, checked against the page images,
  with zooms of the first paragraph on PDF 14. OCR fixes: "1l" → "il" (PDF 13), "jusqu à"
  → "jusqu'à" (PDF 14). Line-end hyphenations joined: "inter-viennent", "anté-rieurs",
  "prévi-sion", "varia-tions", "mathé-matiquement", "nou-veaux".
- Page comments: `page [5] (PDF 13)` (unnumbered in print, number from the page map),
  `page 6 (PDF 14)`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Boundaries

- Starts at the heading "INTRODUCTION." on PDF 13. The head title "THÉORIE DE LA
  SPÉCULATION." above it is the book's title and is left out of the chapter (described in
  a comment). Reviewer: check that this is what the book wants.
- Ends with "recherches ultérieures." on PDF 14, before the short rule and ch2's heading.
- Signature mark "B." and the "1" at the foot of PDF 13 left out, as are the running head
  and page number of PDF 14 and the library's marks (the pencil "5" at the top right of PDF 13,
  and "Digitized by Google").

## Judgments for the reviewer

- PDF 14, line 1: "paraît": the mark over the i is small and worn but peaked, so I read it
  as a circumflex (a comment in the source says so).
- PDF 13: "A côté" printed without the grave on the capital; kept, as the survey asks.
- The title is stored without its final period ("INTRODUCTION." on the page), since PreTeXt
  adds its own punctuation. Capitals become ordinary case.
- French typography: the space before ":" (twice, PDF 13) is a no-break space (`&#xa0;`),
  as scans.md says. There is no space before ";" in "publiée;" (PDF 14), so none is added.

## What looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Space before a colon in French text: write a no-break space (`&#xa0;`) where the page
  prints a space before ":"; add none where the page prints none (e.g. before ";").
