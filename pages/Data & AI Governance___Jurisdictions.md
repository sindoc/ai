title:: Data & AI Governance/Jurisdictions
alias:: Jurisdictions, DAIG Jurisdictions
asset-code:: JRSD
public:: true

- **Jurisdictions** are the active regulatory, contractual, and organisational authorities whose rules govern the [[Data & AI Governance]] platform. They are modelled in [[Singine]] via `TerritorialConstraint` and `TerritorialScope` in `singine/collibra_translator.py`.
- ## Active Jurisdictions
	- | ID | Scope | Instrument | Authority | Singine namespace |
	  | ---- | ---- | ---- | ---- | ---- |
	  | bis-global | GLOBAL | BCBS 239 | Bank for International Settlements | `https://www.bis.org/publ/bcbs239#` |
	  | ir2008-belgium | COUNTRY | IR2008 Engineering Initiative | ir2008.be | `http://ir2008.be/engineering#` |
	  | kbc-brussels | CITY | State Tax Law / GC Function | KBC Group / Belgian legal system | `urn:singine:jurisdiction:be:brussels:` |
	  | c12-mandate | GLOBAL | ws/CLAUDE.md PeriodCode C12 | Singine Workspace Mandate | `http://singine.io/ontology#period/C12` |
- ## Jurisdictional Chain
	- ```
	  BIS (Basel, Switzerland)
	   └─ Basel Committee on Banking Supervision
	       └─ BCBS 239 (2013-01-07)
	           └─ Basel III capital accord parties
	               └─ Central Bank Network (C12 models — almost all central banks)
	                   └─ IR2008 Belgium (ir2008.be/engineering#)
	                       └─ KBC Brussels (State Tax Law / General Counsel function)
	                           └─ Singine C12 Mandate (ws/CLAUDE.md)
	  ```
- ## BIS / BCBS 239
	- The Bank for International Settlements (BIS) is the international organisation of central banks, located in Basel, Switzerland. The Basel Committee on Banking Supervision (BCBS) published BCBS 239 on 2013-01-07, establishing 14 principles for risk data aggregation and reporting.
	- See [[Data & AI Governance/BCBS 239]] for the full principle mapping.
	- BCBS 239 Principle P14 (Home/Host Cooperation) specifically governs cross-border obligations between national jurisdictions — in this case between IR2008 Belgium and the BIS global frame.
- ## IR2008 Belgium
	- The **IR2008 Engineering Initiative** (`http://ir2008.be/engineering#`) is a Belgian engineering framework already encoded in [[Singine]]'s `rdf_ontology.py` as `Namespace.IR2008`.
	- This connects the platform's mathematical/engineering foundations to Belgian regulatory context.
	- See also: Goal G4 in `~/ws/today/00-GOALS` — KBC Brussels → State Tax Law → General Counsel (GC) function.
	- The GC function covers both:
		- a) **Garbage Collection** — data lifecycle management, retention, purge policies
		- b) **General Counsel** — legal function, compliance, risk oversight
- ## KBC Brussels
	- KBC Group is a Belgian financial institution. The GC function (General Counsel) here relates to State Tax Law compliance and legal structuring in Belgium.
	- Status: **open** — Goal G4 in `~/ws/today/00-GOALS`; follow-up pending.
- ## C12 Mandate
	- PeriodCode C12 is the active organisational period defined in `ws/CLAUDE.md`: *Subscriber Import from third-party platforms (Patreon, Ghost, Mailchimp, TinyLetter)*.
	- Scope: global (all subscribers, regardless of origin country).
	- Start date: undocumented. End date: undefined — **DQ-03 Timeliness risk**.
- ## BCBS 239 P14 — Home/Host Cooperation
	- P14 requires cooperation between the home jurisdiction (BIS/BCBS) and host jurisdictions (national implementations). In Singine's implementation:
		- `TerritorialScope.GLOBAL` — BIS/BCBS
		- `TerritorialScope.COUNTRY` — IR2008 Belgium
		- `TerritorialScope.CITY` — KBC Brussels
	- Mediated by `collibra_translator.py`'s `TerritorialConstraint` dataclass.
- ## See Also
	- [[Data & AI Governance]] · [[Data & AI Governance/BCBS 239]] · [[Singine]] · [[Collibra Operating Model]]
