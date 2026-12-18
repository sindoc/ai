title:: Data & AI Governance
alias:: DAIG, Data and AI Governance
asset-code:: DAIG
public:: true
period:: C12
bcbs239:: partial-compliance
jdn:: 2461210
last-assessed:: 2026-06-18

- **Data & AI Governance** (DAIG) is the organisational discipline that unifies [[Data Governance]] (tactical/strategic data operations, standards, quality) with [[AI Governance]] (ethics, monitoring, and accountability for AI systems). Neither discipline is sufficient alone: AI Governance has no foundation without sound Data Governance beneath it.
- ## Umbrella Structure
	- | Domain | Asset Code | Core concern |
	  | ---- | ---- | ---- |
	  | [[Data Governance]] | DAGO | Policies, standards, ownership, quality of data assets |
	  | [[AI Governance]] | AIGOV | Ethics, bias, risk, and accountability of AI systems |
	  | [[Data & AI Governance/DQ Dimensions]] | DQAS | 11 dimensions measuring data quality health |
	  | [[Data & AI Governance/BCBS 239]] | BCBS | BIS regulatory framework for risk data aggregation |
	  | [[Data & AI Governance/Jurisdictions]] | JRSD | Active regulatory and contractual jurisdictions |
	  | [[Data & AI Governance/Three-Clock Model]] | TCLK | Temporal governance across content/meta/time objects |
	  | [[Data & AI Governance/KHCal]] | KHCL | Multi-calendar alignment (Gregorian / Jalali / Hijri Qamari) |
	  | [[Data & AI Governance/Platform Sync]] | SYNC | Databricks/Snowflake metadata sync through Collibra, Singine, and SilkPage |
	  | [[Data & AI Governance/Taxonomy]] | BTRM | Full term hierarchy for this graph |
- ## Two Governance Levels
	- **Data Governance** aligns data operations at tactical and strategic levels with company objectives; mitigates data risks through ownership, lineage, quality rules, and access control.
	- **AI Governance** operationalises the novel requirements of continuously running, black-box AI systems — bias detection, model monitoring, use-case documentation, and risk tiering.
- ## Regulatory Foundation — BCBS 239
	- The [[Data & AI Governance/BCBS 239]] framework (BIS, 2013-01-07) provides 14 principles for effective risk data aggregation and risk reporting. These principles map directly onto the [[Data & AI Governance/DQ Dimensions]].
	- Current BCBS 239 compliance status: **PARTIAL** — P3 (Accuracy & Integrity) and P5 (Timeliness) obligations are DUE as of [[Data & AI Governance/DQ Dimensions|2026-06-18 assessment]].
	- See [[Data & AI Governance/Jurisdictions]] for the full regulatory chain: BIS → Basel III → C12 central bank network → IR2008 Belgium → KBC Brussels.
- ## DQ Health Summary (2026-06-18)
	- Overall score: **MEDIUM** (2 LOW, 1 LOW-MEDIUM, 8 MEDIUM across 11 dimensions)
	- | Score | Dimensions |
	  | ---- | ---- |
	  | LOW | DQ-02 Uniqueness, DQ-06 Consistency |
	  | LOW-MEDIUM | DQ-03 Timeliness |
	  | MEDIUM | DQ-01, DQ-04, DQ-05, DQ-07, DQ-08, DQ-09, DQ-10, DQ-11 |
	- Top risk: `BACKLOG.md` 84 days stale + `~/ws/today/metamodel/` absent = governance blind spot.
	- Full assessment: `~/ws/today/assessment-2026-06-18.md`
	- Collibra day XML: `~/ws/today/collibra-day-2026-06-18.xml`
	- BCBS 239 notebook: `~/ws/singine/main/singine/notebooks/bcbs239-dq-assessment.ipynb`
- ## Temporal Position (KHCal)
	- See [[Data & AI Governance/KHCal]] for the full multi-calendar alignment.
	- | Calendar | Date | Season |
	  | ---- | ---- | ---- |
	  | Gregorian | 2026-06-18 | Late Spring (3 days to Summer Solstice) |
	  | Jalali (Solar Hijri) | 29 Khordad 1405 | Bahar (بهار) — 2 days to Tabestan |
	  | Hijri Qamari (Lunar) | ~3 Muharram 1448 AH | Q1 · Islamic New Year 1448 |
	- Organisational period: [[C12]] — Subscriber Import (no end date defined).
	- Three-clock model: [[Data & AI Governance/Three-Clock Model]]
- ## Collibra Operating Model & Data Categories
	- [[Collibra Operating Model]] is the data governance platform whose five core [[Asset Codes]] (BTRM, BRUL, DQRL, DSET, ATTR) form the base of this graph's type hierarchy.
	- Collibra environment: `lutino.collibra.com`
	- Standard Collibra data category hierarchy (as defined in `lutino.collibra.com`):
		- Personal Data → Biometric · Financial · Health · Behavioural
		- Financial Data → Risk Data · Market Data · Reference Data
		- Operational Data → Process Data · Event Data · Log Data
		- Metadata → Lineage · Governance · Technical
	- To fetch live categories: `GET https://lutino.collibra.com/rest/2.0/assets?typePublicId=00000000-0000-0000-0001-000400000001` (requires authentication via `op item get "lutino.collibra.com"`)
- ## Tools and Pipelines
	- [[Singine]] — CLI + platform; asset code registry; BCBS 239 contract model (`contract_model.py`, `rdf_ontology.py`, `temporal.py`, `fibo_integration.py`); Collibra integration (`singine collibra ...`)
	- [[SilkPage]] — XML/XSLT transformation; four output modes (docbook / skos / dcat / calendar); `singine-bcbs239-notebook.xml` template; `dev.silkpage.markupware.com`
	- [[Data & AI Governance/Platform Sync]] — governed sync route for [[Databricks]] and [[Snowflake]] metadata via [[Collibra Operating Model]], [[Singine]], and [[SilkPage]]
	- [[KnowYourAI]] — risk-tier mapping framework for AI use cases
	- [[AI Governance/Tools]] — bias detectors (gender, age), [[AI Governance/Tools/NannyML]]
- ## Policies
	- [[AI Governance/Policies/AI Use Case Documentation Policy]]
	- [[AI Governance/Policies/AI Monitoring Policy]]
- ## Key Scenarios
	- [[Scenario/Multi-AI/001/Two LLMs Debate a Policy]]
	- [[Scenario/Multi-AI/005/Autonomous Trading Agent with Oversight AI]]
	- [[Scenario/Human-AI/003/AI Diagnostic vs Human Override]]
- ## See Also
	- [[Data Governance]] · [[AI Governance]] · [[Collibra Operating Model]] · [[Asset Codes]]
	- [[Data & AI Governance/BCBS 239]] · [[Data & AI Governance/DQ Dimensions]]
	- [[Data & AI Governance/Jurisdictions]] · [[Data & AI Governance/Three-Clock Model]]
	- [[Data & AI Governance/KHCal]] · [[Data & AI Governance/Taxonomy]]
	- [[Data & AI Governance/Platform Sync]] · [[Databricks]] · [[Snowflake]]
	- [[Singine]] · [[SilkPage]] · [[KnowYourAI]]
