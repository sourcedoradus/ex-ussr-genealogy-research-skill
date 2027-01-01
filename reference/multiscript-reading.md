# Reading Latin, Polish, Russian and Kurrent records

Paraphrased reading guidance. No code, models or data are included. See ../NOTICE.md for attributions.

## Start with the ink

1. First write down the letters and digits as seen, marking doubtful ones with `?`, before fitting the word to a formula or to an expected name.
2. Read names and numbers a second time from a different crop or at a different magnification, and compare the two readings.
3. If it is still unclear, prepare separate copies of the crop: another full-resolution scan of the same record, grey scale, increased contrast, inverted colours, or individual colour channels. Faded iron-gall ink often stands out better in the blue channel. Never overwrite the original image.
4. Build a letter table for the same hand (same pages, year or scribe) from clearly read words, including capitals, ligatures, abbreviations and digits. Compare each doubtful letter with that table and reject readings that need an ascender, descender or loop that is not there.
5. Look for the same person elsewhere: another event, the baptism of a sibling or child, a godparent entry, the duplicate copy of the book. Only then check whether the reading fits the formula and the grammar.
6. Keep the machine output, any corrected or normalised copy, and the human-verified transcription as separate layers, each linked to the page and the position on it.

## Latin parish records

Catholic and Greek Catholic (Uniate) books of the former Polish–Lithuanian Commonwealth were often written in Latin or Polish before switching to Russian. Language and script follow the region, confession and period; check the book itself rather than applying the dates of one region to another.

| Written form | Meaning |
|---|---|
| baptizavi; infans, proles | I baptised; infant, child |
| filius, filia | son, daughter |
| legitimus / illegitimus, spurius | legitimate / illegitimate |
| conjuges legitimi; uxor (ux.) | lawful spouses; wife |
| patrini, levantes, susceptores | godparents |
| copulavi, copulati; testes; bannis praemissis | I married, married; witnesses; after the banns |
| juvenis, virgo; viduus, vidua | unmarried young man, unmarried young woman; widower, widow |
| relicta; olim; piae memoriae (p. m.) | surviving widow; the late; of blessed memory |
| obiit; sepultus / sepulta | died; buried |
| laboriosus | labourer or farmer, a customary epithet |
| generosus, nobilis | gentleman, noble |
| honestus, famatus, providus | customary epithets of standing; record them, but do not treat them as surnames |
| N. N. | unnamed or unknown person |

- Latin names are inflected: the child may be in the accusative (Joannem baptizavi) and the parents in the genitive (filius Matthiae et Agnetis). Keep the written form and put the nominative only in a separate normalised field.
- **anno aetatis suae 70** literally means "in the 70th year", i.e. about 69; **annorum 70** means aged 70. Usage is inconsistent, so derive an interval rather than a single birth year.

## Polish and Russian narrative acts

In the Kingdom of Poland, narrative civil acts were written in Polish (from 1808) and in Russian (1868–1917). Similar narrative acts occur elsewhere under changing administrations.

- Polish: **Działo się** (took place), **stawił się / stawili się** (appeared; the declarant is not necessarily the father), **lat … mający** (aged), **z domu** (née), **rodzice chrzestni** (godparents), **zapowiedzi** (banns), **kawaler / panna** (bachelor / unmarried woman), **wdowiec / wdowa** (widower / widow), **pisać nie umieją** (cannot write).
- Russian: **явился / явились**, **урожденной** (née), **восприемники / воспріемники** (godparents), **оглашенія** (banns), **холостой / дѣвица**.
- Russian acts of the Kingdom of Poland often repeat the names in Latin letters in the margin and give both Old Style and New Style dates. Record the margin spelling as well.
- Women may be distinguished by the ending: Polish **-ówna / -anka** for a daughter and **-owa** for a wife; German **-in** (until about the middle of the 19th century). Strip such an ending only in the search copy.
- A surname could be translated between languages (for example Müller, Młynarz, Molitor). Treat a translated surname as a hypothesis until other details agree.

### Polish–Russian spelling variants

Use these to generate search variants; verify every hit on the scan.

| Polish | Russian rendering |
|---|---|
| w | в |
| ł | л |
| ż, rz | ж |
| ch | х |
| c | ц |
| cz | ч |
| sz | ш |
| szcz | щ |
| ó | о or у |
| ą | он, ом |
| ę | ен, ем |

## Searching recognised pre-reform text

- Keep the transcription exactly as written. Build a separate **search copy** and apply the same normalisation to the query and to the text.
- For that search copy only: unify Unicode forms, replace mixed Latin look-alike letters inside a mostly Cyrillic word, map ѣ→е, і→и, ѳ→ф and remove a word-final ъ. Leave genuinely Latin words (Polish or Latin text) in Latin.
- Do not apply the Russian і→и rule blindly to Ukrainian or Belarusian text, where і is a modern letter.
- Also search inflected forms and pre-reform adjective endings: **-аго / -яго** for modern **-ого / -его**, **-ыя / -ія** for **-ые / -ие**.
- Old month forms include **генваря** (January) and **іюня**. Map each hit back to the original line and check it against the image.

## Kurrent

Lutheran parish books and some records of the Baltic provinces, Volhynia, Congress Poland and German colonies may be in German Kurrent.

- Personal names and place names are often written in Latin script within a Kurrent line. The two scripts in one line need not be read with the same model.
- Kurrent **u** carries a small bow; without it, it resembles **n**. Kurrent **e** can look like a Latin **n**.
- Long **ſ** and **f** both descend below the line; **f** has a cross stroke. Final **s** can resemble 6 or b.
- Capital **R** and **K**, and the digits 8/0, 3/7 and 3/5, are easily confused. Compare with the same hand and with neighbouring dates.
- **v. hier** can mean **von hier** ("from here"); do not read it as a place name.
- A crossed-out word with another word above it: record both, and use the upper one as the scribe's correction only after checking the context.

## Checking a recognition tool before a long run

- Choose a few full pages with different hands, including tables and margins, and transcribe them by hand first.
- Compare the tools on whole pages, not only on clean line crops.
- Score names, places and dates separately from the overall character error rate: a readable page can still miss most surnames.
- Count invented text as a separate error. A phrase that is not on the image is worse than a gap marked as illegible.
- Record which model and version produced each draft. Keep scans local.
- Choose the tool per kind of line (narrative text, table cell, margin note, printed form) by the error measured on your own hand-corrected lines, not by reputation, and record that choice as a human decision.
- Keep human corrections in an append-only list that is re-applied after every machine re-run, so a new recognition pass never overwrites a checked reading.
- Running several local recognisers on one page and highlighting the words they disagree on shows where to look first. On dense cursive most words end up flagged, so it narrows proofreading on clearer hands but does not replace reading the whole entry. Agreement between recognisers is not proof: they can share the same error.

## Indexes at the end of a book

- A book index may be ordered only by the first letter, under the father rather than the child, under the given name, or under the mother's name for an illegitimate child. Marginal additions and inserted leaves are often missing.
- In the log, distinguish "index only" from "read page by page, images x–y". Only the second supports absence within the stated range.
