# l6kg: source layers and reconciled records (design note, no code)

Status: draft, 2026-12-24. Bead: pfsrd2-l6kg. Written after the Feybound overlap (PFSRD2-Parser-9orl).

## Problem

Two parsers write pfsrd2-data today: the AoN parser (from pfsrd2-web) and the corpus converter (from the PDF corpus). Wherever a book has both, they write over each other. Feybound shows it: 51 corpus records and 87 AoN pages, 50 of which pair up, plus Orphne, Marraine and others colliding on one file. The last writer wins, and nothing records which source a field came from.

Comparing the two sources is also the best bug finder we have. The 50 Feybound pairs gave 754 difference rows. Most were converter bugs (wk2s), 12 were AoN errors (Web #82), and one was an AoN parser bug (q9v1). The rest were real differences between print and AoN. We want that comparison on every overlapping record, not just when a person runs it once.

## Decision summary

1. **One repo per source; pfsrd2-data holds only reconciled output.** pfsrd2-data-aon and pfsrd2-data-corpus are laid out like pfsrd2-data, and each parser writes only its own. Devon created both repos on 2026-12-24.
2. **Reconcile is a separate, deterministic step.** It reads the source repos plus checked-in rulings and writes pfsrd2-data. It never parses HTML or PDFs.
3. **Matching identity is explicit.** Records pair through a key plus a checked-in alias table. Anything that fails to match, or is ambiguous, fails the run.
4. **Field rules are few and ordered**, with one checked-in rulings file for exceptions.
5. **Provenance is a schema addition**, not a change to an existing schema.
6. **Monsters and NPCs first.** The other types follow as the converter reaches them.

The rest of this note gives the reasoning and the open questions.

## 1. Identity: which records are the same object

**What exists:** game-ids are `md5("<source>: <page>: <name>")` (universal.game_id_pass). They match across sources only when book, page and name all match exactly. They often don't:
- Jack-o'-lantern: AoN `Jack-o'-lantern`, corpus `Jack-O’-Lantern`. Two converter artefacts: a title-cased caps heading and a curly quote.
- The same book is sometimes cited under different source names (two Guns & Gears, AoN source 98).
- Page numbers are off by one around a page break.

We already have two partial ledgers:
- `pfsrd2-data/game_id_aliases.json`: `aon_id_changed` and others, old → new id
- `PFSRD2-Parser/overrides/corpus_divergences.json`: `identity.unmatched`, with reasons `not_on_aon`, `combined_block`, `aon_title`, `reprint_override`, …

**Proposal:**
- **Match key** = (book code, normalised name, level). Normalisation folds case, curly versus straight quotes and dashes, and whitespace. Page is a tie-breaker, not part of the key, because page numbers drift.
- **Book code**, not source name: the corpus carries it (`corpus.book`). AoN records get it from a mapping from source name to book code, built from the Sources table plus manifest.csv. That mapping is the one new table this needs.
- **Alias table** for pairs the key can't make, as one ledger in the reconcile repo, each entry with a reason and evidence. Fold `identity.unmatched` and the identity parts of `game_id_aliases.json` into it. `game_id_aliases.json` keeps its consumer-facing job, old id → new id for published ids, but is generated from the ledger.
- **Fail loudly:**
  - A record in two or more sources with no pair: error, unless the ledger says why (e.g. `not_on_aon`, `combined_block`).
  - Two candidates for one key: error.
  - A ledger entry that no longer applies: error. This is the existing stale-entry gate, kept.
- **Published game-id:** the reconciled record uses the id of the winning name (see 2). When that differs from an id already published, an `aon_id_changed` alias is added automatically. The vanished-id check stays as the backstop.

## 2. Reconcile rules: which value wins

The order, applied per field:
1. **A checked-in ruling for this record and field**, e.g. an errata hand-fix, or a PM or Devon decision on a disputed value.
2. **Print wins over AoN** (book-ahead-of-aon). The corpus layer is the print.
3. **Unless AoN has the newer printing or errata.** If AoN's object comes from a newer printing than our PDF, or carries errata newer than it, AoN wins for the fields the errata touches (aon-newer-id-overrides, human-sources-diverge). We need each book's printing and errata level, partly recorded already (`corpus.printing`, errata dates in the Sources table). Where the printing is unknown, print wins and the field is flagged.
4. **Structure AoN has and the converter doesn't produce:**
   - Examples: Feybound's degree-of-success fields, `saving_throw`, damage, links to traits and spells, `alternate_link`, aonid.
   - Take the structure from AoN and check its text against print. Where the text agrees, keep AoN's structure. Where it disagrees, print's text wins and the disagreement is reported.
   - Links and aonid always come from AoN, because the corpus has none.
5. **Completeness over trimming:** where print abbreviates ("As wild hunt hound.") and AoN expands, keep the expansion (complete-over-trimmed-for-space). An expansion is not a disagreement.

**Every disagreement is reported, not silently resolved.** Reconcile writes a report per run with one row per disputed field: record, field, AoN value, corpus value, the rule that decided it, and a class (`converter_bug | aon_error | real_difference | unknown`). The class starts as `unknown`. Rulings and known patterns set it. A rising `unknown` count is the signal to triage. That makes the 9orl `compare.py` a permanent part of the pipeline instead of a one-off.

Punctuation-style differences (serial comma, `;` versus `,` before Damage, quote style) are normalised before comparing. Otherwise they bury the real rows: in Feybound they were most of class D.

## 3. Record shape in pfsrd2-data

Additions only (never-edit-published-schemas):
- Top level: `provenance: {sources: ["aon", "corpus"], aon: {aonid, game-id}, corpus: {book, page, printing}, reconciled: "<reconcile version>"}`. The existing `corpus` object moves under this in phase 2. Until then both exist.
- Per field, only where sources disagreed: a `disputes` list on the record, with `{path, chosen: "aon"|"corpus"|"ruling", aon, corpus, class}`. Keeping it sparse keeps the records readable. Undisputed fields carry no per-field provenance, since "from both sources, agreed" is the default.
- No change to existing fields.

Open: should `disputes` be in the published record or only in the reconcile report? The case for publishing it: consumers such as the 521 app could show "AoN says X, print says Y". The case against: noise for most consumers. **Recommendation:** report-only at first, and add it to the schema when a consumer asks for it.

## 4. Where the layers live

Decided by Devon (bead comment, 2026-12-24): one repo per source, `pfsrd2-data-aon` and `pfsrd2-data-corpus`, private, laid out like pfsrd2-data. d20pfsrd gets its own later.

Still open:
- **Where reconcile's code and ledgers live.** PFSRD2-Parser is the natural home for the code (it shares universal/ and the schemas). The ledger (aliases plus rulings) belongs with it in `overrides/`, beside corpus_divergences.json.
- **Privacy:** pfsrd2-data-corpus holds structured data derived from the books, which may be public eventually (corpus-privacy-boundary). Keep it private until Devon says otherwise. The corpus markdown and PDFs never go into it.
- **Superrepo wiring** (submodule or sibling checkout plus dir.conf paths): not done yet, per the bead. It belongs in the first implementation PR, not here.

## 5. Transition

- **Single-source records pass through unchanged.** Reconcile with one input is a copy plus `provenance`. Most of pfsrd2-data today (AoN-only) changes only by gaining `provenance`.
- **Corpus records already in pfsrd2-data** (e.g. monsters/feybound's 51) move to pfsrd2-data-corpus. In pfsrd2-data they get replaced by reconciled records. Where a reconciled file path or game-id differs, that is a removal from pfsrd2-data and waits for phase 2 (hnky).
- **The held overlap (Feybound 50 + 5031)** is the first real reconcile run and its acceptance test. Its expected result is mostly known from REPORT.md: converter bugs fixed or dispositioned, 12 AoN fixes in (Web #82), and real differences classified.
- **Reprint overrides** (newer AoN id wins) stay in the AoN layer, because they are AoN's own semantics. Reconcile sees only the surviving AoN object.

## 6. Order

1. Monsters and NPCs: both sources exist, and the identity ledger already exists for them.
2. Hazards and afflictions: the corpus has them, and there is prior work (corpus_hazards tests).
3. Then each type as the converter gains it.

Spells, families and the other referenced types are needed by the monster reconcile only as link targets. Those links come from AoN (rule 4), so the monster reconcile doesn't wait for them.

## Risks and costs

- **Rule 3 needs errata levels we don't fully have.** Without them, "print wins" can roll back errata AoN already applied. The mitigation is the flag plus the report. Gather errata levels per book before turning on reconcile for that book.
- **The match key mis-pairs two creatures with the same name and level in one book.** The two-candidates check catches it, and the ledger fixes it.
- **The report is too noisy to read.** Punctuation normalisation and known-pattern classes must land with the first run, not later.
- **Scale:** about 10k records, all JSON on disk, so reconcile is a batch job measured in minutes. Nothing about it needs a database or a service. Plain files plus one ledger.

## Not in scope

The d20pfsrd layer, any change to the AoN or corpus parsers beyond writing to their own repos, and UI for disputes.

## Questions for Devon / PM

1. Print-wins when the printing level is unknown: OK as the default, with a flag? (Section 2, rule 3)
2. `disputes` report-only for now, versus in the published record? (Section 3)
3. Reconcile code and ledger in PFSRD2-Parser? (Section 4)
4. Fold `identity.unmatched` into one ledger and generate `game_id_aliases.json` from it? (Section 1)
