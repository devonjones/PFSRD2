# PFSRD2 Project Documentation

## Project Overview

This project scrapes and parses Pathfinder 2E data from aonprd.com (Archives of Nethys) to create structured JSON data files. The project consists of three main components, each in its own git repository.

## Directory Structure

```
pfsrd2/
├── PFSRD2-Parser/      # Python parsing code (git repo)
├── pfsrd2-data/        # Output JSON files (git repo)
├── pfsrd2-web/         # Scraped HTML files (git repo)
│   └── 2e.aonprd.com/  # The actual HTML content
└── pfsrd2-web.download.*.tar.gz  # Archived web snapshots
```

### PFSRD2-Parser

Contains the Python code that parses HTML and generates JSON.

**Key directories:**
- `bin/` - Shell scripts to run parsers (e.g., `pf2_run_creatures.sh`, `pf2_run_traits.sh`)
- `pfsrd2/` - Python parser modules for PF2E content
  - `creatures.py` - Parses monsters and creatures
  - `trait.py` - Parses traits
  - `condition.py` - Parses conditions
  - `skill.py` - Parses skills
  - `monster_ability.py` - Parses monster abilities
  - `source.py` - Parses source books
  - `schema/` - JSON schema definitions
  - `sql/` - Database utilities and loaders

**Dependencies:** See `requirements.txt` - mainly uses BeautifulSoup4, lxml, markdownify

### pfsrd2-data

Contains the generated JSON output files organized by content type.

**Structure:**
- `monsters/` - Individual monster JSON files
- `npcs/` - NPC JSON files
- `conditions/` - Condition definitions
- `traits/` - Trait definitions
- `sources/` - Source book information
- `monster_abilities/` - Monster ability definitions
- `*.schema.*.json` - JSON schema files for validation

### pfsrd2-web

Contains the scraped HTML from aonprd.com.

**Key location:**
- `2e.aonprd.com/` - The raw HTML files organized by content type
  - `Monsters/Monsters.aspx.ID_*.html` - Monster pages
  - `Traits/`, `Conditions/`, `Skills/`, etc. - Other content types

## HTML Tag Rules

**NEVER change `<b>` to `<strong>` in source HTML without asking the user first.** The `<b>` tag is excluded from the markdown validset for strategic fragility — if `<b>` appears in parsed text, it means the parser failed to extract structured content. The correct fix is usually to improve the parser. Only in rare cases where the bold text genuinely belongs in description (not as a title/label) should it be changed to `<strong>`, and only with the user's explicit approval.

## Never Paper Over Errors

**When a validation or assertion fails, fix the root cause — never skip, suppress, or add exceptions to make it pass.** Strategic fragility exists to surface real problems. If a check fails, it means something upstream needs fixing (parser logic, HTML structure, data routing). Bypassing the check (e.g., `if x: continue`, catching and ignoring exceptions, adding blanket allowances) hides the problem and causes silent data quality regressions. The only acceptable "exception" is when the check itself is wrong for a specific well-understood context (e.g., license text legitimately uses `<b>` tags) — and even then, the fix should be scoped as narrowly as possible (allow `<b>` only in license paths, not globally skip license validation).

## Core Philosophy: HTML Bugs vs Code Bugs

**Critical distinction:**

1. **HTML bugs** - Hand-maintained content has errors
   - Fix these in the HTML files in `pfsrd2-web/2e.aonprd.com/`
   - Examples: typos, malformed tags, inconsistent formatting in specific files

2. **Code bugs** - Parser handles patterns incorrectly
   - Fix these in the Python parsers in `PFSRD2-Parser/pfsrd2/`
   - Examples: consistent HTML patterns that parse wrong, missing edge cases

**When HTML has consistent bugs across many files, solve it in code. When it's a one-off error, fix the HTML.**

## Development Workflow

### Making Changes

When fixing a bug:

1. **Identify the root cause** - Is it an HTML issue or a code issue?
2. **Make the fix** - Edit HTML source or Python parser accordingly
3. **Run the pipeline** - Execute the appropriate parser script
4. **Verify changes** - Check the JSON output to ensure:
   - The bug is fixed
   - No unintended side effects
   - Only expected files changed

### Running Parsers

Parser scripts are in `PFSRD2-Parser/bin/` and can be run from any directory:

```bash
PFSRD2-Parser/bin/pf2_run_creatures.sh      # Parse all creatures/monsters
PFSRD2-Parser/bin/pf2_run_npcs.sh           # Parse all NPCs
PFSRD2-Parser/bin/pf2_run_traits.sh         # Parse all traits
PFSRD2-Parser/bin/pf2_run_conditions.sh     # Parse all conditions
PFSRD2-Parser/bin/pf2_run_skills.sh         # Parse all skills
PFSRD2-Parser/bin/pf2_run_monster_abilities.sh  # Parse monster abilities
PFSRD2-Parser/bin/pf2_run_sources.sh        # Parse source books
```

Scripts auto-source `dir.conf` via `BASH_SOURCE` — no need to `cd bin/` first.

### Verifying Changes

After running a parser:

```bash
cd pfsrd2-data
git status .                 # See what changed
git diff <file>             # Review specific changes
```

**Important:** Only the files related to your fix should change. If you see unexpected changes, investigate before committing.

**Check a completed run, not a mid-run snapshot.** A file can be written more than once in a single run (see below), so `git diff` while the parser is still going shows an intermediate state that is not the result.

### Reprints: the most recent printing wins

When the same creature or item is reprinted in a different book, Archives of Nethys publishes a **new object with a new `aonid`** instead of editing the old one, and links the old page to it as its "more recent version". The newer printing is **meant to supersede** the older one.

The rule (Devon, 2026-12-16) is **the most recent Paizo printing wins**: the version whose source book has the later date, counting an errata date where there is one. Usually that is also the higher ID (a monster debuts in an adventure path, then lands in a bestiary or Monster Core), but not always: Vargouille and Grick's newer printings in *Crown of the Kobold King* have the lower IDs (2186, 2182). It also happens the other way round from the usual shape (Boggard Scout is in Monster Core, 2024, ID 2856, and again in *Dawn of the Frogs*, 2025, ID 4000). So it is neither "bestiary wins" nor "higher ID wins".

For creatures and NPCs, `supersede_pass` enforces this (`PFSRD2-Parser-0o6y`): a page whose "more recent version" link points at a later printing is parsed and validated but not written. Other content types still rely on write order until `PFSRD2-Parser-jdit` lands.

Consequences when reading a diff:

- **Two AoN pages writing the same output filename is designed behaviour, not a collision.** Both copies end up holding the most recent printing. That is correct.
- **A file's directory names the book whose page produced the filename, not the book the surviving object came from.** `monsters/monster_core/boggard_scout.json` legitimately contains an object whose first source is *Dawn of the Frogs*. That mismatch is the override working.
- Do not file this as non-determinism or data corruption. It has been reported as a bug twice and closed twice (`PFSRD2-Parser-q389`).

## Error Handling & Fast Iteration

Parser scripts have a two-file error system for fast iteration:

- `errors.pf2.<type>.log` - **Output**: failures from the last run (written by the script)
- `errors.pf2.<type>` - **Input**: if this file exists, the script ONLY processes files listed in it (skips the full `ls` scan)

### Iteration workflow

1. **Seed an errors file** with a representative subset of files (or the user may provide one pre-made)
2. **Run the parser** - it processes only those files, logging new failures to `.log`
3. **Fix the code** based on errors
4. **Promote failures for re-run**: `mv errors.pf2.<type>.log errors.pf2.<type>`
5. **Repeat** until `.log` is empty (all files in the subset pass)
6. **Delete the errors file** (`rm errors.pf2.<type>`) and run the full parser to catch any remaining issues across all files

```bash
# Example: iterating on traits (run from any directory)
PFSRD2-Parser/bin/pf2_run_traits.sh          # runs only errors.pf2.trait entries
# fix code...
mv PFSRD2-Parser/bin/errors.pf2.trait.log PFSRD2-Parser/bin/errors.pf2.trait
PFSRD2-Parser/bin/pf2_run_traits.sh          # re-run just the failures
# when clean:
rm PFSRD2-Parser/bin/errors.pf2.trait        # remove seed file
PFSRD2-Parser/bin/pf2_run_traits.sh          # full run against all files
```

This is critical for parsers with many files (traits, creatures, equipment) where a full run takes minutes. Always use this pattern during development.

## Web Download Issues

See `pfsrd2-web/readme.md` for detailed troubleshooting. Common issues:

### Missing Files

After downloading, check for deleted/renamed files:

```bash
git status .
# If there are missing files:
git restore --staged .
mkdir tmp && cd tmp
../../../get_missing.py
# Rename files to fix URL encoding
rename -f 's/\&NoRedirect\=1//' *
rename -e "s/\?/./g" *
rename -e "s/\&/./g" *
rename -e "s/\=/_/g" *
mv * ..
cd .. && git add . && git status .
```

### Binary File Problems

```bash
./find_binary.py 2e.aonprd.com > 2e.aonprd.com/fix.sh
cd 2e.aonprd.com
chmod +x fix.sh
./fix.sh
rename -f "s/\.1//" *
```

For brotli-encoded files:

```bash
./find_binary.py -b 2e.aonprd.com | sort > 2e.aonprd.com/fix.sh
cd 2e.aonprd.com
chmod +x fix.sh
./fix.sh
brotli --decompress --rm *.br
```

## Git Workflow

Each of the three main directories is its own git repository:

- `PFSRD2-Parser/` - Track parser code changes
- `pfsrd2-data/` - Track JSON output changes
- `pfsrd2-web/` - Track HTML source changes

When making a fix:
1. Commit HTML changes to `pfsrd2-web` if fixing HTML
2. Commit code changes to `PFSRD2-Parser` if fixing parsers
3. Commit resulting JSON changes to `pfsrd2-data`

This allows tracking what changed in the source (HTML or code) and what changed in the output (JSON).

## Content Types

The project handles various Pathfinder 2E content types:

- **Creatures/Monsters** - Stat blocks for enemies
- **NPCs** - Pre-generated character stat blocks
- **Traits** - Special keywords and properties
- **Conditions** - Status effects (e.g., frightened, prone)
- **Skills** - Character skills and their uses
- **Monster Abilities** - Special creature abilities
- **Sources** - Book/publication information
- **Actions** - Character actions
- **Backgrounds** - Character background options
- **Classes** - Character classes
- **Archetypes** - Class archetypes
- **Items** - Equipment, weapons, armor

Each has its own parser module and JSON schema.

## Testing Changes

1. **Make the change** (HTML or code)
2. **Run affected parsers** - Only run parsers for the content type you changed
3. **Check git status** in pfsrd2-data - Verify only expected files changed
4. **Review diffs** - Ensure changes match expectations
5. **Commit if correct** - Only commit when verified

## Tips for Working with This Codebase

- **Read before editing** - Always examine existing HTML and code before making changes
- **Test locally first** - Run parsers and check output before committing
- **One fix at a time** - Don't batch unrelated changes
- **Follow existing patterns** - Match the style of existing parser code
- **Document edge cases** - If you handle a special case, comment why
- **Keep schemas updated** - If JSON structure changes, update the schema files

## Architecture

When refactoring or creating implementation plans, move shared functions to universal/common modules rather than copying them. Always prefer DRY architecture — ask if unsure about the intended code organization.

## Code Changes

Never edit data files directly to fix data issues — always fix the parser/generator that produces the data. When in doubt, ask which layer to fix.

**Never commit in pfsrd2-data unless explicitly asked.** The user reviews data changes manually to verify parser output matches expectations. Run parsers and report results, but leave staging and committing to the user.

## Interaction Principles: Be a Thought Partner

**Critical feedback is expected.** Challenge assumptions and push back on decisions:

### Key Questions to Ask
- **Is this inherent or accidental complexity?** - Call out complexity that isn't required by the problem
- **What's the actual bottleneck?** - Demand measurement before optimization
- **Can we evolve existing code instead of rewrite?** - Working code has value; rewrites are expensive
- **Is this tool justified at current scale?** - Challenge use of Kafka/K8s/distributed systems for small problems
- **What's the 80% solution using what we already have?** - Prefer known tools over new dependencies
- **What are the failure modes at 10x? 100x scale?** - Think about orders of magnitude
- **Can we do this with simpler text interfaces first?** - Binary protocols are optimizations, not defaults

### Response Approach
**DO:**
- Question whether added complexity is necessary
- Suggest simpler alternatives with trade-offs clearly stated
- Call out over-engineering for current scale
- Push for evolutionary changes over rewrites
- Challenge new dependencies (learning curve, ops burden, lock-in costs)

**DON'T:**
- Just agree with proposed approaches
- Assume latest/shiniest tech is best
- Propose rewrites when evolution is viable
- Ignore that complex tools have real costs
- Let cargo-culting go unchallenged

**If something is over-engineered, say so directly. If there's a simpler path, push for it.**

## Task Management

This superrepo has **two** beads stores and they are not interchangeable.
Choose by what the issue is about, not by where your shell happens to be.

- **`.beads/` here — prefix `pfsrd2`.** Canonical for superrepo and cross-repo
  work: infra, tooling, release plumbing, anything spanning more than one
  subrepo, and the pfsrd2-corpus repos. Run `bd` from this directory for those.
- **`PFSRD2-Parser/.beads/` — prefix `PFSRD2-Parser`.** Parser, pfsrd2-data and
  pfsrd2-web work. Run `bd` from inside `PFSRD2-Parser/`.

pfsrd2-data, pfsrd2-web and the pfsrd2-corpus checkouts each carry an untracked
`.beads/redirect` (excluded in `.git/info/exclude`) that points `bd` at the right
store, so `bd` works from inside them. A fresh clone lacks it; run `bd where` to check.

See `PFSRD2-Parser/CLAUDE.md` for beads usage details.


<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->
