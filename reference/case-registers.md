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
`search_id, timestamp, target_person_ids, goal, query, language, source, filters, access_route, result_status, artifact_ids, blocker, next_step`

`access_route`: direct / regional tunnel / web archive. `result_status`: found / empty / partial / not indexed / blocked / pending user.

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
