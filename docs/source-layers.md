# l6kg: source layers and reconciled records (design note, no code)

Status: draft, 2026-12-24. Bead: pfsrd2-l6kg. Written after the Feybound overlap (PFSRD2-Parser-9orl).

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
  - standing rules: straight apostrophes, dropping a trailing parenthetical
  - per-record ledger entries: `identity.name` (49 today) and `identity.page` (124)
  - the record keeps its printed name and page; only the id follows AoN
- `corpus_aliases`: `identity.unmatched` entries (reasons `not_on_aon`, `combined_block`, `aon_title`, `reprint_override`) explain corpus blocks with no AoN twin. `is_miss` fails the alias gate on any corpus block that is neither paired nor explained, and on any entry that no longer applies.
- AoN reprints (the newer AoN object overrides the older, PFSRD2/CLAUDE.md "Reprints") are resolved inside the AoN layer. Reconcile sees one AoN object per game-id.

So reconcile pairs by game-id and nothing else. The gate is the existing one-sided check: every corpus record must pair with an AoN record or carry an `identity.unmatched` entry. That is what stops a missed pair becoming two "single-source" records that pass straight through: the unpaired corpus record fails `is_miss` first.

**The published game-id is the AoN id** whenever an AoN record exists, because that is what `identity_pass` already gives both sides. A corpus-only record keeps its corpus id. Print winning a field, including `name`, never re-ids a record: ids stay stable, and the vanished-id check (`pf2_check_game_ids --before`) keeps its meaning. Example: after PFSRD2-Web #83, AoN 5031 is `Jack-o'-Lantern` (print's heading, Feybound p124). The corpus has `Jack-O’-Lantern`, title-cased from the caps stat-block heading (a wk2s converter bug). Pairing them needs one `identity.name` entry, or a fix to the converter's title-casing.

**Book and printing data** come from the corpus `printings.tsv`, as `book_meta` already reads them. Its columns are `code`, `aon_source`, `printing`, `aon_edition`, `aon_errata` and `pdf_vs_aon_errata`. No new table. An AoN record's book is the one for its `sources[0]`, the same source its game-id hashes.

## 2. Reconcile rules: which value wins

Applied per field of a paired record:

1. **A ruling in the ledger** for this record and field.
   - Its shape: `{book, creature, field, printed, aon, chosen, evidence}`, which is the existing corpus_divergences entry plus `chosen`.
   - It is stale, and the run fails, when either source value no longer equals the `printed`/`aon` it was written against.
2. **Print wins over AoN** (Devon 2026-12-22: "when in doubt, we want to be accurate with the book ahead of AoN").
3. **Unless AoN carries newer errata.** When `printings.tsv` says AoN has errata our PDF lacks (`pdf_vs_aon_errata`), AoN wins on a disagreeing field and the row is reported.
   - Today `printing` is `unknown` for 89 of 92 books, so this rule needs that data filled in before it can work. See question 1.
4. **Structure only AoN has:** links, aonid, degree-of-success fields, `saving_throw`, damage. These come from AoN, with their text checked against print.
5. **Expansions:** print sometimes abbreviates where AoN writes the text out in full. An expansion is recognised only by a closed list of patterns, starting with a print text of the form `As <creature>.` or `As <creature>, but …`. On a match, AoN's text is used, and the `but …` override must appear in it or the row is a dispute. Any other text difference is a dispute.

**Every difference is a report row; nothing is resolved silently.** That includes a field present on one side only: AoN filling content the converter dropped (e.g. Feybound's missing Cantrips lists) is a row, not a quiet merge.

One row type serves both the report and any later in-record use: `{game-id, path, aon, corpus, chosen, rule, class}`.
- `aon` and `corpus` are `null` when absent.
- `rule` is 1–5, or the ruling's ledger id.
- `path` names list elements by name, not by index, e.g. `defense.automatic_abilities[Wild Gaze].text`, because abilities and spells reorder.
- `class` is one of `converter_bug | aon_error | real_difference | unknown`. Rulings and known patterns set it.
- **Ratchet:** each book's `unknown` rows are checked in, and a run that adds one fails. This is how a converter regression surfaces.

**Normalisation is for comparison only** and is a closed list: curly versus straight quotes, and en-dash, minus and hyphen. All 53 punctuation rows in the Feybound data are one of these. The published value is the winning source's text, unnormalised.

## 3. Record shape in pfsrd2-data

- A reconciled record carries both `aonid` and `corpus`, as both sources already write them. **Today's creature and hazard schemas forbid that:** they require exactly one of the two (`oneOf`). Relaxing it is a contract change, so it needs a new schema version, not an in-place edit.
- Nothing else in the record changes. There is no `provenance` object: `aonid` and `corpus` already say which sources fed the record.
- Disputes are **report-only** at first (one report per run, the row type above). They go into the record and schema only when a consumer asks for them (question 2).

## 4. Where things live

- Source layers: `pfsrd2-data-aon` and `pfsrd2-data-corpus`, private. The corpus layer holds structured data derived from the books; the corpus markdown, PDFs and dump repos never go in it.
- Reconcile code: PFSRD2-Parser, which already holds universal/, the schemas, `identity_pass` and the gate. Its ledger stays `overrides/corpus_divergences.json`.
- Superrepo wiring of the two new repos (checkout plus dir.conf paths): the first implementation PR, not this note.

## 5. Transition

- **Single-source records pass through unchanged**, and that is tested: output equals input, byte for byte. Most of pfsrd2-data today is AoN-only.
- **Determinism is tested:** two runs over the same inputs give identical output and an identical report.
- **Corpus records already in pfsrd2-data** (e.g. 51 in monsters/feybound) move to pfsrd2-data-corpus. Where a reconciled path differs, it is a removal from pfsrd2-data and waits for phase 2 (pfsrd2-hnky).
- **Acceptance test: the held Feybound overlap (50 pairs + 5031).** It passes when:
  - the gate reports no unexplained miss;
  - every one of the 754 rows in the 9orl comparison either reappears as a report row or is accounted for by a fix that has since landed (Web #82, wk2s fixes) or by normalisation;
  - no row is `unknown` without a checked-in entry.
  The comparison (`REPORT.md`, `rows.json`, `compare.py`) is at `~/.cache/9orl-orphne/diff` on ares, as noted on the bead. It moves into the reconcile tests, privately, when implementation starts.

## 6. Order

1. Monsters and NPCs: both sources exist, and so do `identity_pass` and the gate.
2. Hazards and afflictions: the corpus has them.
3. The other types as the converter reaches them.

Spells and families are needed by the monster reconcile only as link targets, and links come from AoN (rule 4).

## Risks

- **Errata data.** With `printing` unknown for nearly every book, rule 2 can roll back errata AoN already has, and rule 3 can't prevent it. Mitigation: fill `printings.tsv` for a book before reconciling it, or take question 1's other answer.
- **Report noise:** handled by the closed normalisation list plus the `unknown` ratchet, from the first run.
- **Scale:** pfsrd2-data has about 25k JSON records excluding images, and monsters and NPCs are about 4.8k of them. All are files on disk, so reconcile is a batch job measured in minutes; plain files are enough.

## Not in scope

The d20pfsrd layer; parser changes beyond writing to their own repo; UI for disputes.

## Questions for Devon / PM

1. Where a book's printing or errata level is unknown and print and AoN disagree, should print win (with the row reported), or should AoN's value stand until the level is recorded?
2. Should disputes be report-only for now, or published in the record?
3. Is relaxing the `aonid`-xor-`corpus` constraint as a new schema version the right contract change for reconciled records?
