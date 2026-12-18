title:: Data & AI Governance/DQ Dimensions
alias:: DQ Dimensions, 11 DQ Dimensions, data quality dimensions
asset-code:: DQAS
public:: true

- The **11 DQ Dimensions** are the standard data quality measurement axes applied to the [[Data & AI Governance]] workspace. Each dimension maps to one or more [[Data & AI Governance/BCBS 239|BCBS 239 principles]] and carries a status from the latest workspace assessment.
- Assessment date: **2026-06-18** | Period: [[C12]] | Overall: **MEDIUM**
- Assessment file: `~/ws/today/assessment-2026-06-18.md`
- Collibra day XML: `~/ws/today/collibra-day-2026-06-18.xml`
- ## Dimensions
	- ### DQ-01 · Completeness
		- **Score: MEDIUM** | BCBS 239: P4
		- Open BACKLOG items (13 open checkboxes); `collibra-edge.jar` absent; `~/ws/today/metamodel/` empty; `ai` submodule unsynced.
		- **Action**: Populate `metamodel/`; resolve `ai` submodule; prioritise GRPC-001 and TD-005.
	- ### DQ-02 · Uniqueness
		- **Score: LOW** | BCBS 239: P3
		- 3 of 6 `td/` files were exact duplicates; `00-GOALS` ≈ `00-GOALS.save`. Resolved 2026-06-18: duplicates archived to `~/ws/archive/td-2026-06-18/`.
		- **Action**: Confirm archive complete; prevent re-creation via `day-roll.sh`.
	- ### DQ-03 · Timeliness
		- **Score: LOW-MEDIUM** | BCBS 239: P5, P10
		- `BACKLOG.md` 84 days stale (2026-03-26); `td/` files last updated 2026-06-11 (7 days); `~/ws/today/` was empty at start of day.
		- **Action**: Re-baseline BACKLOG; run `day-roll.sh` nightly; weekly BACKLOG review cadence.
	- ### DQ-04 · Validity
		- **Score: MEDIUM** | BCBS 239: P9
		- `td/000` contained raw HTML in plaintext task store (now archived); `H Only` annotation undocumented; `<process-xml/>` element opaque in `00-GOALS`.
		- **Action**: Document `H Only`; define minimal task entry schema.
	- ### DQ-05 · Accuracy
		- **Score: MEDIUM** | BCBS 239: P3, P7
		- Goals 3 and 4 in `00-GOALS` have no status; BACKLOG may not reflect current state; `~/ws/today/metamodel/` missing despite being referenced.
		- **Action**: Audit goal status; verify BACKLOG vs actual C12 state.
	- ### DQ-06 · Consistency
		- **Score: LOW** | BCBS 239: P3
		- `mule` repo: 4 local modifications + 1 commit ahead of remote; `ai` journals untracked; `silkpage` has 3 uncommitted changes; `~/ws/today/` was empty vs referenced.
		- **Action**: Stage and commit `mule` and `silkpage` changes; address `ai` journals.
	- ### DQ-07 · Integrity
		- **Score: MEDIUM** | BCBS 239: P3
		- `ai` submodule `knowyourai-framework` pointer ≠ working tree; `collibra/CLAUDE.md` → `~/ws/today/metamodel/` is dangling; SHIV-001 open breaks `collibra().init()`.
		- **Action**: `git submodule update --init` in `ai`; populate `metamodel/`; add integrity test.
	- ### DQ-08 · Conformity
		- **Score: MEDIUM** | BCBS 239: P6, P9
		- All CLAUDE.md files conform well; `td/` naming undocumented; `--!>` is malformed HTML comment close (should be `-->`) in `00-GOALS`; `H Only` undocumented.
		- **Action**: Fix `--!>` in `00-GOALS`; document `td/` naming convention.
	- ### DQ-09 · Accessibility
		- **Score: MEDIUM** | BCBS 239: P2, P11
		- All 5 repos locally cloned; `lutino.collibra.com` connectivity unverified; `~/ws/today/metamodel/` absent; `ai/journals/` untracked.
		- **Action**: Verify Collibra DGC connectivity; populate `metamodel/`; commit or gitignore `ai/journals/`.
	- ### DQ-10 · Relevance
		- **Score: MEDIUM** | BCBS 239: P8
		- C12 import adapter work not visible in active branches (branch is `feat/cv-and-serve-subcommands`); LinkedIn assets in `td/` were off-topic (archived).
		- **Action**: Create `feat/c12-subscriber-import` branch in singine; confirm C12 work is tracked.
	- ### DQ-11 · Credibility
		- **Score: MEDIUM** | BCBS 239: P1
		- `collibra/main` and `singine` HIGH; `ai` and `silkpage` MEDIUM; `mule` LOW-MEDIUM; `td/BACKLOG` LOW.
		- **Action**: Commit unstaged changes across repos to restore credibility signal.
- ## Score Summary
	- | Score | Count | Dimensions |
	  | ---- | ---- | ---- |
	  | LOW | 2 | DQ-02, DQ-06 |
	  | LOW-MEDIUM | 1 | DQ-03 |
	  | MEDIUM | 8 | DQ-01, DQ-04, DQ-05, DQ-07, DQ-08, DQ-09, DQ-10, DQ-11 |
	  | **Overall** | — | **MEDIUM** |
- ## See Also
	- [[Data & AI Governance]] · [[Data & AI Governance/BCBS 239]] · [[Collibra Operating Model]]
