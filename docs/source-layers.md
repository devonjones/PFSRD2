# l6kg: source layers and reconciled records (design note, no code)

Status: design approved by Devon, 2026-12-24 (answers below). Bead: pfsrd2-l6kg. Written after the Feybound overlap (PFSRD2-Parser-9orl).

## Problem

Two parsers write pfsrd2-data today: the AoN parser (from pfsrd2-web) and the corpus converter (from the PDF corpus). Where a book has both, they write over each other. Feybound has 51 corpus records and 87 AoN pages, and 50 of them pair up. Orphne, Marraine and others collided on one file. The last writer wins, and nothing records which source a field came from.

Comparing the two sources is also the best bug finder we have. The 50 Feybound pairs gave 754 difference rows. Behind them were:
- converter bugs (PFSRD2-Parser-wk2s)
- 12 AoN errors (PFSRD2-Web #82)
- one AoN parser bug (PFSRD2-Parser-q9v1)
- real differences between print and AoN

We want that comparison on every overlapping record, not as a one-off.

## Decision summary

1. **One repo per source; pfsrd2-data holds only reconciled output.** `pfsrd2-data-aon` and `pfsrd2-data-corpus` are laid out like pfsrd2-data, and each parser writes only its own (Devon, 2026-12-24).
2. **Reconcile is a separate, deterministic step.** It reads the two source repos and the existing ledger and writes pfsrd2-data. It parses no HTML or PDF.
3. **Pairing is by game-id, as it already is.** The corpus converter already gives a corpus record its AoN twin's game-id. Reconcile adds no matching scheme of its own.
4. **One ledger, the one we have:** `PFSRD2-Parser/overrides/corpus_divergences.json` holds pairing exceptions and field rulings.
5. **Field rules are few and ordered, and every disagreement is reported.**
6. **Monsters and NPCs first.**

## 1. Identity: pairing records

What exists, and stays:
- `universal.game_id_pass`: game-id = md5 of `"<source>: <page>: <name>"` from `sources[0]`.
- `corpus_creatures.identity_pass` gives a corpus record the game-id of its AoN twin, not one from its printed name and page:
  - standing rules: straight apostrophes, dropping parentheticals other than `(Subtier …)` labels
  - per-record ledger entries: `identity.name` (49 today) and `identity.page` (124)
  - the record keeps its printed name and page; only the id follows AoN
- `corpus_aliases`: `identity.unmatched` entries (reasons `not_on_aon`, `combined_block`, `aon_title`, `reprint_override`) explain corpus blocks with no AoN twin. The alias gate (`is_miss`) decides which blocks need such an entry, and fails on one that lacks it or on an entry that no longer applies.
- AoN reprints (the newer AoN object overrides the older, PFSRD2/CLAUDE.md "Reprints") are resolved inside the AoN layer. Reconcile sees one AoN object per game-id.

So reconcile pairs by game-id and nothing else. Its pairing check is new, small and reads the two source layers, never pfsrd2-data:
- every corpus record must have an AoN record with the same game-id (after resolving `game_id_aliases.json`), or an `identity.unmatched` entry;
- anything else fails its book, including a corpus record that only shares a name and level with an AoN record;
- each book's record set is checked in (in pfsrd2-data-corpus, section 4): every corpus game-id in the book, marked paired or unmatched. A run whose set differs from it fails its book. Without that, a corpus record that vanishes would leave its AoN twin to pass through as single-source, and a vanished corpus-only record would go unnoticed. It replaces the earlier pair set.

`is_miss` cannot be this check. It was written for today's overwrite model: it passes a block already published as corpus-only, and a same-name, same-level reprint, because `convert_book` vetted both before writing to pfsrd2-data. It keeps its job, which is generating aliases.

**The published game-id is the AoN id** whenever an AoN record exists. A corpus-only record keeps its corpus id. Print winning a field, including `name`, never re-ids a record: ids stay stable, and the vanished-id check (`pf2_check_game_ids --before`) keeps its meaning. Example: after PFSRD2-Web #83, AoN 5031 is `Jack-o'-Lantern` (print's heading, Feybound p124). The corpus has `Jack-O’-Lantern`, title-cased from the caps stat-block heading (a wk2s converter bug). Pairing them needs one `identity.name` entry, or a fix to the converter's title-casing.

**Book and printing data** come from the corpus `printings.tsv`. The columns reconcile uses are `code`, `aon_source` and `pdf_vs_aon_errata` (`book_meta` reads only the first two today). No new table. A pair's book, and a corpus-only record's, is the corpus record's `corpus.book`, not the AoN source: one AoN source can map to two `printings.tsv` rows (Guns & Gears, Dark Archive). An AoN-only record's books are every `printings.tsv` code its `sources[0]` source maps to through `aon_source`; it may have none.

## 2. Reconcile rules: which value wins

Applied per field of a paired record, in this order; the first rule that applies decides:

1. **A ruling in the ledger** for this record and path.
   - Its shape: the existing corpus_divergences entry fields (`id`, `book`, `creature`, `evidence`) plus `game-id` (the record it applies to; `creature` stays as a readable label), `path` (row syntax), `aon` and `corpus` as the parsed JSON values it was written against, `chosen` (`aon` or `corpus`) and `class`.
   - It is stale, and its book fails, when either source value no longer equals the one stored. A ruling no record and path uses also fails its book.
   - The existing entries store markup and a prose `encoding`, so they can't be compared directly. They are evidence, not rulings: each is rewritten into this shape when it is first used.
2. **A class that names a culprit decides.** A `converter_bug` row chooses AoN and an `aon_error` row chooses corpus, even when the chosen side is absent: the other side's value is known to be wrong (wk2s for the corpus). A ruling whose `chosen` contradicts its class fails its book. Once the bug is fixed the row disappears and its ruling goes stale, so it is removed. AoN errors are still fixed in pfsrd2-web where we can (Web #82); the class only covers the gap.
3. **One-sided fields: the side that has the content wins.** Rules 5 and 6 choose between two values; they never make an absent value win.
4. **Expansions:** print sometimes abbreviates where AoN writes the text out in full. An expansion is recognised only by a closed list of patterns, starting with a print text of exactly `As <creature>.`, where AoN's text is used. Any other text difference, including `As <creature>, but …`, is a dispute.
5. **AoN carries newer errata.** When `printings.tsv` says AoN has errata our PDF lacks (`pdf_vs_aon_errata`), AoN wins.
   - `pdf_vs_aon_errata` is filled for every book on AoN: 40 say "AoN lists no errata", 7 "unknown: no PDF date", the rest give a PDF date. It is free text, so reconcile accepts only known forms and fails the book on any other.
   - "unknown: no PDF date" is not an accepted form (Devon, 2026-12-24). Neither side wins by default: the book fails until its level is recorded. The corpus lane settles the 7 levels by checking AoN and Paizo errata entries against our text, as it did for PZO12010.
6. **Otherwise print wins** (Devon 2026-12-22: "when in doubt, we want to be accurate with the book ahead of AoN").

**Links follow their text.** The corpus also carries links, saving throws and damage; saves and damage are compared like any other field. A field's links are compared as one value (its list of link targets) at path `<field>.links`, not key by key. A links row is reported and ratcheted, but the rules don't decide it on its own: the published links are those of the field's published text, so the row takes `chosen`, `rule`, `ruling` and `class` from the text's row, and a ruling on that `.links` path fails its book. When the text has no row (equal after normalisation, so AoN's text is published), the row has `chosen: aon` and `rule: null`, and a pattern or a ruling on the `.links` path classes it; such a ruling must have `chosen: aon`. A corpus link's target is already an AoN target, because the converter resolves its targets against AoN.

**Every difference left after normalisation (below) is a report row; nothing is resolved silently.** That includes a field present on one side only: AoN filling content the converter dropped (e.g. Feybound's missing Cantrips lists) is a row, not a quiet merge.

One row type serves both the report and any later in-record use: `{game-id, path, aon, corpus, chosen, rule, ruling, class}`.
- `aon` and `corpus` are `null` when absent.
- `chosen` is `aon` or `corpus`. `rule` is the number (1–6) of the rule that decided it (for links, see above); `ruling` is the ledger id when the rule is 1 and `null` otherwise.
- `path` names list elements by name and occurrence, not by index, e.g. `defense.automatic_abilities[Wild Gaze].text` or `offense.offensive_actions[Melee#2]`, because abilities and spells reorder and names repeat. Elements pair by name after normalisation. An element with no partner is a one-sided row under its own side's name (AoN 5080 `FFocus Gaze` vs corpus `Focus Gaze` gives two rows; classed `aon_error`, rule 2 keeps only `Focus Gaze`).
- `class` is one of `converter_bug | aon_error | real_difference | unknown`. Rulings and known patterns set it; a row neither labels is `unknown`, and a book with any `unknown` row fails.
- **Ratchet:** each book's whole report is checked in (in pfsrd2-data-corpus, section 4) as `(game-id, path, aon, corpus, chosen, class)` tuples. A run whose set differs from it in either direction fails the book; a fix that removes rows re-checks the set in with the fix. Rulings and patterns label rows, and through rule 2 a label can decide a value, but none can remove a row or hide a change. This is how a converter regression surfaces.

**Normalisation is for comparison only** and is a closed list: curly versus straight quotes, and en-dash, minus and hyphen. All 53 punctuation rows in the Feybound data are one of these. Values equal after normalisation are not a dispute and get no row; AoN's text is published, so existing records don't churn from straight to curly quotes. Otherwise the published value is the winning source's text, unnormalised.

**Which books are reconciled, and what failing means.** A reconciled book is one listed in `PFSRD2-Parser/overrides/reconciled_books` (book codes only, so it can be public), or one with a corpus record, a checked-in report, record set or ruling. The list is kept in a different repo from the corpus layer, so a missing or truncated pfsrd2-data-corpus can't make a reconciled book look AoN-only: a listed book with no corpus records or no checked-in files fails. A book is added to the list in the same commit that first checks in its files. Only reconciled books get the checks; a book with AoN records only passes through with none of them (section 5).
- Every failure in this note belongs to a reconciled book: pairing, the record set, the ratchet, a stale, unused or contradictory ruling, an errata form, or an `unknown` row. A reconciled book with no checked-in report or record set fails until its first ones are reviewed and checked in; one whose checked-in files have no records left fails too, so a vanished book can't skip the ratchets.
- Every reconciled book needs a `printings.tsv` row, or it fails. A book with a paired record must have an `aon_source` that names a real AoN source and an accepted errata form (rule 5); anything else fails it, so a misspelt source can't skip rule 5. The not-on-AoN sentinels (`corpus_creatures.NOT_ON_AON`) with an empty `pdf_vs_aon_errata` are accepted only for a book with no paired record.
- A failed book is withheld whole: reconcile writes none of its records, and pfsrd2-data keeps its previous output for them (a new book gets none). An AoN record is withheld when any of its books failed, and so is every record whose game-id is in a failed book's checked-in record set, whatever its `sources[0]` says (an alias or reprint twin). Nothing is removed. Other books are still written.
- An unreadable ledger, `printings.tsv` or `reconciled_books` belongs to no book: the run writes nothing.
- A run with any failure exits non-zero and lists every failed book with its reasons, so a withheld book is never silent. This per-book scope refines Devon's "fails the run" (Answers, item 1).

## 3. Record shape in pfsrd2-data

- A reconciled record carries both `aonid` (from the AoN record) and `corpus` (from the corpus record). **Today's creature and hazard schemas forbid that:** they require exactly one of the two (`oneOf`). Relaxing it is a contract change, so a new schema version allows both (Devon, 2026-12-24), not an in-place edit.
- Nothing else in the record changes. There is no `provenance` object: `aonid` and `corpus` already say which sources fed the record.
- Disputes are **report-only** at first (one report per run, the row type above). They go into the record and schema only when a consumer asks for them (Devon, 2026-12-24).

## 4. Where things live

- Source layers: `pfsrd2-data-aon` and `pfsrd2-data-corpus`, private. The corpus layer holds structured data derived from the books; the corpus markdown, PDFs and dump repos never go in it.
- Reports and record sets: each book's checked-in report and record set live in pfsrd2-data-corpus. PFSRD2-Parser and pfsrd2-data are public, and a report quotes every disputed value of a book in bulk. Rulings stay in the public ledger: each is one hand-written value pair, as the existing entries' `evidence` already quotes print. Its `aon` and `corpus` values are for short values, about the size of today's longest `evidence` (333 characters). A ruling that would need a whole ability or description on the print side is not checked in publicly; it goes to the PM first, and its book stays failed until the PM decides where it lives.
- Reconcile code: PFSRD2-Parser, which already holds universal/, the schemas and `identity_pass`. Its ledger stays `overrides/corpus_divergences.json`.
- `convert_book` today leaves every AoN-twinned block out: `full-present`, blocks whose id is an alias (`_aliased_row`, e.g. Boggard Scout) and same-name-and-level matches sent to review (`existing_match`). For reconcile it must write all of them to the corpus layer, or there is nothing to compare. Alias generation (`corpus_aliases`) must also read the AoN layer, since reconciled records in pfsrd2-data carry `corpus`. This is the first implementation PR's parser change.
- Superrepo wiring of the two new repos (checkout plus dir.conf paths): the first implementation PR, not this note.

## 5. Transition

- **Single-source records pass through unchanged**, and that is tested: output equals input, byte for byte. Most of pfsrd2-data today is AoN-only.
- **Determinism is tested:** two runs over the same inputs give identical output and an identical report.
- **Corpus records already in pfsrd2-data** (e.g. 51 in monsters/feybound) move to pfsrd2-data-corpus. Where a reconciled path differs, it is a removal from pfsrd2-data and waits for phase 2 (pfsrd2-hnky).
- **Failure cases are tested,** one each: an unpaired corpus record, a stale ruling, an unused ruling, a ruling on a `.links` path, an unknown errata form, an "unknown: no PDF date" level, a ruling whose `chosen` contradicts its class, an `unknown` row, a reconciled book with no checked-in report or record set, checked-in files for a book with no records left, a listed book whose corpus layer is missing, a `.links` ruling where the text has a row, a misspelt `aon_source`, a vanished corpus-only record, an AoN twin outside a failed book's sources but in its record set, and an unreadable ledger and `printings.tsv`; and, for both the record set and the report, one new entry and one lost entry. Each test runs two books, one failing. The failing book's records, single-source ones included, must be left byte for byte (a new book gets no files); the other book must still be written; the run must exit non-zero and name the failing book. The unreadable-input cases write nothing and exit non-zero.
- **Book scope is tested:** an AoN-only book with no report or record set passes through unchanged; a corpus-only book not on AoN, with an empty errata field and its (empty) report and record set checked in, passes; and an AoN-only record whose source maps to two books, one of them failed, is withheld.
- **Each value rule is tested on the published record,** one case each: rules 1–6, a links row whose text has a row, a links row whose text has none, and two values equal after normalisation (AoN's text is published and no row is written). Rule 2 is tested with the chosen side absent, both ways.
- **Acceptance test: the held Feybound overlap (50 pairs + 5031).** The first implementation PR checks in its inputs privately (both sides' JSON for the 51 records, as of pfsrd2-data 0e10396 and a parse of pfsrd2-web at the merged Web #82/#83). Reconcile's own comparison is checked against 9orl's `rows.json` (754 rows). Its rows are per leaf field, keyed by AoN id and compare.py's own locations, so they don't line up one-for-one with report rows; the PR defines the mapping and checks it in as the first fixture. 9orl's `compare.py` dropped links, so link rows (at most one per field) are new. The test passes when:
  - the pairing check passes;
  - every `rows.json` row is covered by a report row: same record, the report path the checked-in mapping gives for that row, and each side equal to or containing the row's value after normalisation (an absent value matches `null`). Or it is listed in the PR as fixed since (Web #82, wk2s fixes) or removed by normalisation, and every report row is either covered by the fixture or new (links);
  - every row is classed by a ruling or a pattern (a hand decision is written as a ruling), and the set is checked in. No row is left `unknown`.
  `rows.json` is at `~/.cache/9orl-orphne/diff` on ares, as noted on the bead, with the scripts and `REPORT.md` that made it. Only the mapped fixture moves into the reconcile tests, privately.

## 6. Order

1. Monsters and NPCs: both sources exist, and so does `identity_pass`.
2. Hazards and afflictions: the corpus has them.
3. The other types as the converter reaches them.

Spells and families are needed by the monster reconcile only as link targets, and link targets come from AoN (Links, section 2).

## Risks

- **Errata data.** The 7 books with an unknown errata level can't be reconciled until the corpus lane records their levels (rule 5). Until then they fail, rather than letting print roll back errata AoN already has.
- **Scale:** pfsrd2-data has about 25k JSON records excluding images, and monsters and NPCs are about 4.8k of them. All are files on disk, so reconcile is a batch job measured in minutes; plain files are enough.
  - The cost that matters is review, not compute. Feybound gave about 15 rows per pair (754 rows, 50 pairs). Measure how many of Feybound's rows need a hand ruling before starting a second book.

## Not in scope

The d20pfsrd layer; parser changes beyond writing to their own repo (plus the `convert_book` change above); UI for disputes.

## Relation to pfsrd2-5wt

pfsrd2-5wt (Devon 2026-12-10) is the corpus→pfsrd2-data reconciliation pass this note designs: match the same object from the same book, explain and record each difference, pick corpus, aon or merged. The differences: pairing here is by game-id through `identity_pass` instead of by sources[] and edition, and the output is a separate layer instead of edits in place. 5wt is folded into l6kg (Devon, 2026-12-24) and closed with a pointer once this note merges.

## Answers (Devon, 2026-12-24)

1. **Unknown errata level:** neither side wins by default; an unknown errata level fails the run until the corpus lane settles it, by checking AoN and Paizo errata entries against our text. Our refinement (section 2): the failure is scoped to that book, which is withheld, and the run still exits non-zero.
2. **Disputes:** report-only.
3. **Schema:** yes, a new schema version that allows both `aonid` and `corpus`.
4. **pfsrd2-5wt:** folded into l6kg, closed with a pointer once this note merges.
