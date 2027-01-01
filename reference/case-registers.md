# Case registers and templates

Generic layout. Adapt column names to the user's tracker if one exists. Keep case files outside the skill folder.

## Folder layout

```
<case>/
  case-intake.md
  person-register.csv
  artifact-register.csv
  claims-register.csv
  relationship-register.csv
  search-log.csv
  coverage.csv
  leads.csv
  missing-documents.md
  research-state.md
  final-report.md
  photos/
  scans/
  export/            # local GEDCOM exports
```

## Columns

**person-register.csv**
`person_id, preferred_label, living_status, names_as_written, name_variants, birth_estimate, death_estimate, places, historical_jurisdictions, relatives_as_reported, occupation_or_estate, confession_as_recorded, source_artifact_ids, candidate_status, merge_or_split_rationale, notes`

**artifact-register.csv**
`artifact_id, captured_at, source_title, url_or_path, source_type, archive, archival_reference, record_date, place_as_written, language_script, person_ids, names_as_written, summary, originality, directness, independence_group, legibility, reading_confidence, access_notes, sha256, related_claim_ids, notes`

`archival_reference` holds archive + fond / opis / delo / list (or frame, entry number). `originality`: original image / index / transcription / copy / retelling / testimony.

**claims-register.csv**
`claim_id, claim_text, subject_person_ids, claim_type, artifact_ids, supporting_independence_groups, contradicting_artifact_ids, status, rationale, next_action`

**relationship-register.csv**
`relationship_id, person_a_id, relationship_type, person_b_id, tie_kind, claim_ids, supporting_artifact_ids, contradicting_artifact_ids, independence_groups, status, rationale`

`tie_kind`: biological / legal / adoptive / foster / step / household / hypothesis.

**search-log.csv**
`search_id, timestamp, target_person_ids, goal, query, language, source, filters, access_route, result_status, artifact_ids, blocker, next_step, disallowed_inference, repeat_when`

`access_route`: direct / regional tunnel / web archive. `result_status`: found / empty / partial / not indexed / blocked / pending user. For `empty`, fill `disallowed_inference` (what the empty result does not show) and `repeat_when` (the new basis that would justify repeating it); see `search-validation.md`.

**coverage.csv**
`coverage_id, source, parish_or_collection, record_type, years, status, last_checked, gaps_and_notes`

`status`: done / partial / index only / not checked / lost / needs request.

**leads.csv**
`lead_id, date, source, person_or_topic, what_was_found, url_or_reference, decision, reason`

`decision`: pending / promoted to registers / rejected / collateral line.

## missing-documents.md template

| person or branch | principal missing document | archive and reference (if known) | which gap or hypothesis it decides | status |
|---|---|---|---|---|

## Maiden-name candidate table

| candidate | records mentioning her | for | against | deciding record | status |
|---|---|---|---|---|---|

## GEDCOM citation example (5.5.1, generic)

```
0 @I1@ INDI
1 NAME Given /Surname/
1 BIRT
2 DATE 12 MAR 1880
2 PLAC Village, Uyezd, Governorate
2 SOUR @S1@
3 PAGE fond 0, opis 0, delo 0, l. 0
3 DATA
4 TEXT "verbatim excerpt as written"
1 NOTE status: single-source [A-0001]
0 @S1@ SOUR
1 TITL Metric book of the parish church, births, 1880
1 REPO Regional archive
1 NOTE https://example.org/record-link
```

Replace every placeholder with real values from the registers; never leave invented references.

## Consistency checks before export

Run these on the registers or a GEDCOM copy before exporting or publishing a tree. Each hit is a question to resolve against the records, not an automatic correction.

- **Parent age.** Flag a mother younger than about 13 or older than about 52 at a child's birth, and a father younger than about 14 or older than about 80. Old Style / New Style differences and estimated birth years can explain small overruns.
- **Posthumous births.** A child born more than about 10 months after the father's death, or any child born after the mother's death, points to a wrong date, a wrong parent or a namesake.
- **Order of events.** A child born before a parent, a marriage before the age of about 13, or a burial before the death date needs re-reading of the scan.
- **Loops and duplicates.** A person who becomes their own ancestor, or a family link that appears on one person but not the other, usually means two namesakes were merged or a pointer is broken.
- **Later life events.** Before attaching a baptism or a death to an ancestor, look at what happens to that person afterwards: a child who died in infancy cannot be the ancestor, and a death cannot belong to a man who fathers children years later.
- **Weakest link in a line.** A lineage is only as strong as its least certain parent link. Every ancestor above an unproven link is uncertain *as an ancestor*, even when each of their own records is solid. Mark the generation from which a line is uncertain in reports and exports instead of letting proven links above a hypothesis read as proven.
- **Possibly living.** Treat anyone without a recorded death who was born less than about 110 years ago as possibly living: keep them out of public exports and do not research them.
- **Stable source identifiers.** Never delete or reuse an artifact or source ID. If a source turns out to be wrong or a duplicate, mark it withdrawn with a reason and keep the row, so that older citations still resolve.

## One event, several copies

The same baptism, marriage or death often survives in several places: the parish original, the consistory duplicate, a later extract or certificate, an index card, a family letter retelling it. Give such entries a shared event key and keep each copy with its own locator, so an audit can see that they describe one event. Copies derived from one entry are not independent corroboration of each other; count them once when weighing evidence, and treat a difference between them (a date, an age, a spelling) as a copying question to resolve against the earliest copy.
