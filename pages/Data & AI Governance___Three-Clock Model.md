title:: Data & AI Governance/Three-Clock Model
alias:: Three-Clock Model, content-meta-time, temporal governance model
asset-code:: TCLK
public:: true

- The **Three-Clock Model** is a temporal governance framework that recognises that objects in a data governance system are not subject to a single, uniform sense of time. Instead, three distinct classes of object each operate on their own clock, with different rates of change and different meanings of "current."
- This model is the foundation of the [[Data & AI Governance/KHCal]] calendar system and is encoded in the Collibra day XML format (`~/ws/today/collibra-day-YYYY-MM-DD.xml`).
- ## The Three Clocks
	- ### Clock 1: Content (fast clock)
		- **What**: Code commits, XML/XSLT files, Logseq pages, generated artifacts
		- **Timescale**: Hours to days
		- **Time means**: *When was this last changed? When should it change next?*
		- **Today's position (2026-06-18)**:
			- `silkpage` and `mule` have uncommitted content (hours old)
			- `singine` and `collibra` are fresh (2 days)
			- 3 of 5 repos have uncommitted changes — content-clock is ahead of the versioned record
		- **Health signal**: When content-clock races ahead of meta-clock, governance debt accumulates.
	- ### Clock 2: Meta (slow clock)
		- **What**: CLAUDE.md files, BACKLOG.md, governance docs, PeriodCode descriptions
		- **Timescale**: Weeks to months
		- **Time means**: *When was this last reviewed/governed? When is the next review due?*
		- **Today's position (2026-06-18)**:
			- CLAUDE.md files: current (reviewed Jun 14–15, 2026)
			- BACKLOG.md: **84 days stale** (last updated 2026-03-26) — critical gap
		- **Health signal**: Meta lags content by design, but 84 days on BACKLOG exceeds any acceptable review cycle.
	- ### Clock 3: Time (organisational clock)
		- **What**: PeriodCodes (C12, C13…), fiscal quarters, ISO dates, Julian Day Numbers — time IS the object
		- **Timescale**: Organisational periods (start/end defined by mandate, not wall-clock)
		- **Time means**: *What period are we in? What are the milestone boundaries?*
		- **Today's position (2026-06-18)**:
			- PeriodCode: C12 — active
			- Start: undocumented
			- End: **undefined** — DQ-03 risk; P5 BCBS 239 obligation at risk
		- **Health signal**: No end date on C12 = no governance boundary = infinite scope creep risk.
- ## Three-Clock Position Today
	- | Clock | Object type | Today's state | Signal |
	  | ---- | ---- | ---- | ---- |
	  | Content | Repos, files | 3/5 repos dirty | Content ahead of record |
	  | Meta | CLAUDE.md, BACKLOG | BACKLOG 84d stale | Governance debt invisible |
	  | Time (org) | C12 PeriodCode | No end date | Scope undefined |
- ## Calendar Alignment
	- The three governance clocks are distinct from — but aligned with — the three calendar systems in [[Data & AI Governance/KHCal]]:
	- | Governance clock | Calendar analogue | Today's convergence |
	  | ---- | ---- | ---- |
	  | Content (fast) | Gregorian (daily) | 2026-06-18 — 3 days before Solstice |
	  | Meta (slow) | Jalali (monthly/seasonal) | 29 Khordad — 2 days before Tabestan |
	  | Time (org) | Hijri Qamari (year/period) | 3 Muharram — Islamic New Year 3 days old |
	- **Convergence note**: All three calendars are simultaneously at transition boundaries on 2026-06-18. This is a rare alignment of three "new beginnings" within a 3-day window — organisational (C12 active), solar (summer imminent), lunar (year newly opened).
- ## Collibra Representation
	- In [[Collibra Operating Model]], the day is a `TIME_PERIOD` asset in the `Operational Calendar` domain. The three-clock model determines which governance community owns the day:
		- Content objects → governed by the Development Community (repo owners)
		- Meta objects → governed by the Governance Community (policy owners)
		- Time objects → governed by the Enterprise Architecture Community (period code owners)
	- See `~/ws/today/collibra-day-2026-06-18.xml` for the XML encoding.
- ## In Singine
	- Encoded via `singine/temporal.py` (`TemporalParser`), `singine/contract_model.py` (`TermType.TEMPORAL`, `TermType.RECURRING`), and `singine/rdf_ontology.py` (`Namespace.TIME`).
	- The notebook `~/ws/singine/main/singine/notebooks/bcbs239-dq-assessment.ipynb` loads all three packages (meta, content, time) as dataclasses aligned to this model.
- ## See Also
	- [[Data & AI Governance]] · [[Data & AI Governance/KHCal]] · [[Data & AI Governance/DQ Dimensions]]
	- [[Singine]] · [[Collibra Operating Model]]
