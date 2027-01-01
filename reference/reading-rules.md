# Reading rules for handwritten and printed records

Paraphrased from the reading instructions of verso-genealogy/verso (metric books and revision lists), the articles of verso-genealogy/articles, and the scan-reading guidance of the kinship-research skills. No code from those projects is included.

## Before reading

1. **Check that the file is complete.** Compare the frames with the first and last folio of the дело. A gap in frame numbers is not a defect (the cover may be frame 1); a missing folio side is. Complete a gap from the online copy if one exists, without deleting anything.
2. **Find the parts.** In a metric book the running header names the part: part 1 births, part 2 marriages, part 3 deaths. A blank strip can be a part title page. Note part boundaries and inserted leaves for the next session.
3. **Use OCR text of an aggregator only to locate** a family in a file; read every hit on the scan itself.
4. Save the full-resolution image where the site permits it. Validate downloaded files (an error page saved as `.jpg` is common).
5. Write crops and working files outside the folder of frames, so that frame numbering does not shift.

## Metric books (метрические книги)

- The spread is the verso (об, left) plus the next leaf's recto (right). The verso usually carries numbers, dates and the child and parents (part 1), the couple (part 2) or the deceased (part 3). The recto carries godparents or sureties; in part 3 it carries cause of death, confessor and burial place.
- Crop to the name columns. Part 1 keeps the column of the child's name next to the parents; part 3 keeps the age column.
- **Two scales, both required.** The part crop locates the record. Then re-crop every name that will be recorded at 4–5× or more. Check any reading that changes a conclusion at high magnification.
- **Facing pages:** take the same horizontal band from both halves so the row at one height is the same record. Follow the ruled line between records across the gutter. If the rows do not line up, count: the k-th ruled record below the column titles on the recto is the k-th on the verso. If the row is still open, write the godparents with `?` and note which other record they may belong to.
- **Entry numbers:** read the column header. Part 1 numbers boys and girls separately, so the same number appears twice in a year.
- **Search by bare patronymics too:** families could be written without a surname, and one surname in the plural can cover a whole list.
- **Where errors cluster:** surnames of sureties, fathers and godparents, much more than a child's given name. A surname that the parish records do not otherwise contain is the first thing to re-crop.
- **Saints' calendar:** when the ink fits two given names, the names commemorated near the birth date can narrow the choice. The enlarged crop decides; the calendar never overrides what the ink says.
- **Ages in part 3** follow a convention of the file and can change between years (years in one year, months in another). Do not carry the convention across years unchecked. Keep fractions as written (2½, 4¾ months).
- A part boundary can separate the last marriages from their sureties; say so rather than borrowing names from the next part.
- Look for the scribe's corrections above the line.
- Read backs, stamps and margin notes.

## Revision lists (ревизские сказки)

Locating one household in a long revision list is a search problem, not a transcription problem.

1. **Work backwards one revision at a time** from the revision where the family is known.
2. Read each member's age at the previous revision, and convert it to the revision being searched. The gaps between revisions are fixed, for example:

   | revision | previous | gap (years) |
   |---|---|---|
   | 1745 | 1719 | 26 |
   | 1762 | 1745 | 17 |
   | 1795 | 1782 | 13 |
   | 1811 | 1795 | 16 |
   | 1816 | 1811 | 5 |
   | 1834 | 1816 | 18 |
   | 1850 | 1834 | 16 |
   | 1858 | 1850 | 8 |

   (Revisions were not held everywhere in every year; check which revisions survive for the region.)
3. **Search by the household fingerprint** — a head of a given age plus sons and other members of given ages — not by the name. Several ages agreeing within a year is strong identification; a common name is not.
4. **Age arithmetic detects errors.** The two age columns of one person differ by exactly the gap. If they do not, suspect a misreading and re-crop before believing either number.
5. **Sweep cheaply:** the left margin holds household numbers and heads' names. Build an index of household number to page, then jump to the predicted band. Household order is broadly kept between revisions; sample two pages to estimate.
6. The margin can clip patronymics and cannot show a man listed as a son in another household. An empty margin sweep does not prove absence; widen the crop or sweep by given name.
7. Never fill an illegible age by arithmetic from the other column; leave it out and say why.
8. Count the people of each household against the page.
9. **Expand repeat marks.** Lists and censuses often replace a repeated word with a ditto sign, a dash or a word such as «тоже», «его же», «того же» or «оного». In the transcription put the repeated word in square brackets, for example «[крестьянин]»; if it is unclear which word is repeated, write [uncertain]. Social status, village and owner are the values most often lost this way.

## Confession lists (исповедные росписи)

- The household number stands in the leftmost column against the first line of the household. The neighbouring "number of people" columns count people, not households.
- Men and women are numbered separately through the whole list. Within one sex the numbers run on without gaps; a break means a misread number, a missed line or a wrong column — look again.
- The age column (male / female) decides the sex when a name reading disagrees.
- A name can wrap onto a second line without its own age. Count ages and people before writing.
- There is no previous-revision column, and ages drift between lists. Identify a household by its shape (head, wife, sons in birth order, daughters-in-law), cross-checked with metric books.

## Civil registry (ЗАГС, from 1918)

- Entries often give ages, birthplaces, occupations and addresses of both parties, and parents' names. Full copies (повторные свидетельства, выписки) can carry margin notes.
- Records of the last decades may be closed for privacy; do not try to get around that.

## Printed pre-reform texts

- Gazetteers (списки населённых мест), memorial books (памятные книжки), diocesan gazettes and address books are printed in pre-reform orthography. A Tesseract model trained for printed pre-reform Russian reads them far better than the standard Russian model. Standard OCR is weak on handwriting.
- Printed editions normalise place names; check the original spelling when the place matters.

## Mixed scripts

- In western provinces records may mix Cyrillic, Latin and Polish. Read Cyrillic and Latin lines with the matching approach, and keep both spellings. See [multiscript-reading.md](multiscript-reading.md).

## Recording a reading

- Names as written; an unwritten patronymic stays unwritten, never recovered from another record.
- Information taken from another record (a father's patronymic, a maiden name) goes into a note, not into the transcription.
- Mark the reading confidence of each name and date: clear / probable / uncertain.
- Record contested readings instead of choosing silently.
- Keep superseded readings in a list so that corrections reach every place that used the old reading.
- If the expected name is already known, transcribe first and compare afterwards; otherwise you read what you hope to see.
- **Blind second reading.** For decisive entries, or periodically in a long run, copy the images under neutral file names (A01, A02…), keep the key separately, and have a second reader (a person or a separate agent session) transcribe without the expected names or the first reading. Compare and reopen the image at every difference. An AI re-reader may share the first reader's biases, so this narrows errors but is not full independent confirmation.

## Calendar: Old Style and New Style

- Church, civil and most official records of the Russian Empire before February 1918 are dated by the Julian calendar (Old Style). The Soviet switch made 31 January 1918 (O.S.) followed by 14 February 1918 (N.S.).
- The gap is 11 days in the 18th century (from 1 March 1700), 12 days in the 19th century (from 1 March 1800), and 13 days from 1 March 1900 until the switch.
- Family trees, gravestones, Soviet documents and online trees often give a pre-1918 birth date already converted to New Style, sometimes without saying so. Before declaring a mismatch, compare the record date with the tree date both as written and shifted by the gap for that century.
- A date that matches only after conversion is a match to test, not proof: two different people baptised in the same parish can share a date. Check parents, godparents and place on the record itself.
- Polish, Lithuanian and Catholic parishes in the Russian Empire often wrote both dates (e.g. "6/18"); record both as written.
- In the registers, keep the date exactly as written and note the calendar (O.S./N.S.) separately; convert only in a derived column.

## Contradiction checks after reading

Each finding is a reason to look at the scan again, not a correction:
- a child's name not supported by saints commemorated near the birth;
- a wedding during a fast or on a day when the Church did not marry;
- a christening or burial long after the birth or death;
- an age below the marriage minimum of the time;
- a burial age contradicted by the birth record (often a unit error, or a namesake child);
- children of one couple born too close together;
- a birth year derived from a burial age that a later record overturns.

If the scan shows that the book itself is wrong, record that as the book's error; if the reading was wrong, fix the reading.
