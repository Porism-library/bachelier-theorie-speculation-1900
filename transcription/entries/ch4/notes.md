# Notes: ch4, Opérations fermes (printed pp. 41-45, PDF 49-53)

## What was done
- Pass 1: read the five page images and the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed from the heading "OPÉRATIONS FERMES." (two-thirds down PDF 49) to just before "OPÉRATIONS A PRIME." (PDF 53). Prose from the OCR checked against the page images; every formula, number with a superscript, accent in doubt and italic word read on 300-600 dpi zooms (`zoom/`).
- Pass 3: `./scan validate` clean; every reference has its target.

Structure: opening paragraphs with no head, then five titled `paragraphs` for the bold run-in heads (Écart probable; Formule de la probabilité dans le cas général; Probabilité de l'achat au comptant; Probabilité de l'achat ferme; Avantage mathématique des opérations fermes), as ch2 does. No figures, no numbered items, no macros added, no cross-references to other entries (the references "a déjà été traitée", "comme je l'ai déjà fait remarquer" are verbal and point nowhere precise).

Display count per page (page and file agree): PDF 50: 2 (b, k in two rows; a = 5√t) plus one table; PDF 51: 4; PDF 52: 5 plus one table; PDF 53: 2.

## Looks wrong in the original (kept as printed)
- PDF 50, table: "» 10 » … a = 16,13". With a = 5√t, 10 days gives 15,81; the other rows (45, 30, 20 days) agree with the formula. Zoomed: the page prints 10 and 16,13. A comment marks it in the source.

## Faint or worn marks (sensible reading kept, commented)
- PDF 50: "b =: 0,264": the "=" is broken; read as "=".
- PDF 51: "α =: ± 9": the "=" is faint; read as "=".
- PDF 51, last line: "connaitre" shows no visible circumflex (worn); written "connaître", the spelling the entry prints on PDF 50.

## Judgments for the reviewer
- PDF 51: the écart probable is α (fish-tail glyph, no stem) in "(−α, +α)", "∫₀^α p dx = 1/4", "α = ±46", "α = ±9", per the conventions' a/α rule.
- PDF 51: "b₁ = (365/307) b = 0,313" stands at the start of a line, left-aligned and running on into the sentence, so it is inline `<m>`, not a display.
- PDF 50, 52: the two small tables with dot leaders and ditto marks (») are bare `tabular`s; the dot leaders are left out, the ditto marks kept as cells.
- PDF 52, 53: the stand-alone italic statements ("Neuf fois sur dix …", "L'avantage d'une opération ferme …") are `<p><em>…</em></p>`, per the survey's notation note.
- PDF 52: "0,64 :" and the next line "L'opération a deux chances sur trois de réussir." are separate paragraphs, as printed (line break, indent); the second line is roman, not italic.
- "3 °/₀" (PDF 50) written "3&#xa0;%" and centimes as `46^{\mathrm{c}}`, following ch2.
- Accents checked on zooms: "paraît" (PDF 53), "croît" (PDF 52 and 53), "connaître" (PDF 50) all print the circumflex.

## Renumbered divisions
None.

## Conventions to add
- Old percent sign "°/₀" written "&#xa0;%", and centimes as `^{\mathrm{c}}` in maths (as ch2 already does).
- Tables with dot leaders: dot leaders dropped, ditto marks "»" kept as cells of a bare `tabular`.
