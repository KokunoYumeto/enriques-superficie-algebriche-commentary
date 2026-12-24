# A mathematical commentary on Federigo Enriques, *Le superficie algebriche* (1949)

A commentary in English on Enriques's treatise on algebraic surfaces, section by section: what the book proves, what it takes from earlier work and what is known today, with worked examples. Where a statement or a step needs a correction, it gives the
complete reason: a calculation, an example or a reference. It covers the Introduction and all eleven chapters.

**Since 24 December 2026 the commentary is Part III of the edition of the book**, linked section by section with the Italian text and the English translation:

- [PDF of the edition](https://github.com/KokunoYumeto/enriques-superficie-algebriche/blob/main/pdf/Enriques_Le_superficie_algebriche_Italian_English_Commentary.pdf); the commentary begins on PDF page 673
- LaTeX: [Introduction and Chapters I–VI](https://github.com/KokunoYumeto/enriques-superficie-algebriche/blob/main/tex/enriques_commentary_1.tex),
  [Chapters VII–XI](https://github.com/KokunoYumeto/enriques-superficie-algebriche/blob/main/tex/enriques_commentary_2.tex)
- the edition is also [2612.03254 on Hexagon](https://hexagonmath.org/2612.03254)
- [What changed on 24 December 2026](CHANGES_2026-12-24.md): two new sections on Chapter VIII, answers to questions that the book leaves open, and some remarks of ours that were wrong

Maxim Leyenson scanned the book and gave us the scan. Without it neither the edition nor the commentary would exist. Pages 284 and 285, which are missing in that scan, were read in the scan of the
[Edizione Nazionale delle Opere di Federigo Enriques](https://www.federigoenriques.org/).

## What is in this repository

- [Audit records](audit/records/): the notes of November 2026 from which the commentary was written. For each range of pages: `claims.csv` (every definition, theorem, lemma, formula and claim, with its status and, where one is needed, the correction),
  `transcription_corrections.csv` (readings checked against the scan), `commentary.md` (the auditor's notes) and `method_and_limits.md` (what was read and what could not be settled). They stay as they were written: where they differ from the
  commentary, the commentary holds.
- [METHODOLOGY.md](METHODOLOGY.md): how the edition and the commentary were made, with the prompts used.
- Earlier versions: [releases](https://github.com/KokunoYumeto/enriques-superficie-algebriche-commentary/releases) with the commentary as a PDF of its own; its LaTeX is in the
  [state of the repository of 22 December 2026](https://github.com/KokunoYumeto/enriques-superficie-algebriche-commentary/tree/commentary-2026-12-22/commentary).

## How it was made

The commentary was written by AI models. ChatGPT in Pro mode (OpenAI) compared the edition page by page with the scan of the print, in six audits (November 2026), and wrote the commentary from its notes. Claude Opus 5.5 and Claude Opus 5.6 (Anthropic), both
at effort max, revised the wording. In Chapter VIII, Sections 7 and 18 and most of Sections 2, 3, 6 and 8, and in Chapter X the end of Section 17, are by Claude Opus 5.6 at effort max; another instance (effort high) calculated these parts again. No human
mathematician has reviewed the commentary. Some mistakes will remain: please report them as issues, with the page.

## Rights

The commentary quotes Enriques's book, which is in the public domain in the European Union (Enriques died in 1946). To the extent that we hold rights in the AI-produced commentary and audit records, they are dedicated to the public domain under
CC0 1.0. This work is published for educational, non-profit purposes, and we claim no rights we do not hold. If you hold rights in this work and object to its publication here, please open a GitHub issue and we will take it down.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
