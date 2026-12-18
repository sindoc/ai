title:: Data & AI Governance/Taxonomy
alias:: DAIG Taxonomy, Data & AI Governance term hierarchy
asset-code:: BTRM
public:: true

- A tight taxonomy of terms within the [[Data & AI Governance]] umbrella, grounded in [[Asset Codes]] and referencing both the [[Collibra Operating Model]] and the work carried out during PeriodCode [[C12]].
- Structure: **Umbrella → Pillars → Leaf concepts**. Every term carries its asset code where assigned.
- ## Level 1 — Umbrella
	- **Data & AI Governance** (DAIG) — the unifying discipline. All terms below live under this umbrella.
- ## Level 2 — Pillars
	- | Pillar | Code | Definition |
	  | ---- | ---- | ---- |
	  | Data Governance | DAGO | Policies, ownership, quality, lineage, access, retention of data assets |
	  | AI Governance | AIGOV | Ethics, bias, monitoring, accountability for AI systems |
	  | Data Quality | DQAS | 11-dimension framework for measuring data health |
	  | Regulatory Compliance | BCBS | BCBS 239 — 14 principles from BIS |
	  | Temporal Governance | TCLK | Three-clock model governing content / meta / time objects |
	  | Jurisdictions | JRSD | Active legal and contractual authorities |
	  | Calendar Alignment | KHCL | KHCal: Gregorian / Jalali / Hijri Qamari alignment |
- ## Level 3 — Data Governance (DAGO)
	- | Term | Code | Description |
	  | ---- | ---- | ---- |
	  | Business Term | BTRM | A defined term in the business vocabulary |
	  | Business Rule | BRUL | A rule governing data or process behaviour |
	  | Data Quality Rule | DQRL | A testable data quality constraint |
	  | Data Set | DSET | A named collection of data |
	  | Attribute | ATTR | A column or field within a Data Set |
	  | Policy | PLCY | A governance policy |
	  | Period Code | PRDC | An organisational work period (C12, C13…) |
	  | DQ Assessment | DQAS | A dated workspace health snapshot |
	  | Collibra Operating Model | COLB | The Collibra platform's governed metamodel |
- ## Level 3 — AI Governance (AIGOV)
	- | Term | Code | Description |
	  | ---- | ---- | ---- |
	  | AI System | AISYS | A deployed AI system |
	  | AI Model | AIMDL | An underlying AI model |
	  | Scenario | SCEN | An event from AI's life involving ≥2 AI systems or 1 AI + human |
	  | Use Case | UCAS | An AI use case with documented risk profile |
	  | Sensitive Attribute | SNSA | A demographic or behavioural attribute carrying bias risk |
	  | Bias Type | BIAS | A category of AI bias |
	  | AI Risk | AIRK | A risk category for AI systems |
	  | Self-Aware Entity | SAE | An entity with capacity for self-awareness |
	  | Entity | ENTT | A top-level ontological entity |
	  | Reference Dataset | RDAT | A canonical reference dataset |
	  | Large Language Model | LLMD | A large language model |
	  | Human-AI Relationship | HAIR | One of five AI role tiers (Tool → Autonomous) |
- ## Level 3 — Data Quality (11 DQ Dimensions)
	- | Dimension | ID | BCBS 239 | Score 2026-06-18 |
	  | ---- | ---- | ---- | ---- |
	  | Completeness | DQ-01 | P4 | MEDIUM |
	  | Uniqueness | DQ-02 | P3 | LOW |
	  | Timeliness | DQ-03 | P5, P10 | LOW-MEDIUM |
	  | Validity | DQ-04 | P9 | MEDIUM |
	  | Accuracy | DQ-05 | P3, P7 | MEDIUM |
	  | Consistency | DQ-06 | P3 | LOW |
	  | Integrity | DQ-07 | P3 | MEDIUM |
	  | Conformity | DQ-08 | P6, P9 | MEDIUM |
	  | Accessibility | DQ-09 | P2, P11 | MEDIUM |
	  | Relevance | DQ-10 | P8 | MEDIUM |
	  | Credibility | DQ-11 | P1 | MEDIUM |
- ## Level 3 — Regulatory (BCBS)
	- | Term | Code | Description |
	  | ---- | ---- | ---- |
	  | BCBS 239 Framework | BCBS | BIS 2013-01-07; 14 principles |
	  | Jurisdiction | JRSD | An active legal/regulatory territory |
	  | Regulatory Framework | BRUL | A formal rule set from a regulator |
	  | Territorial Scope | JRSD | GLOBAL / COUNTRY / CITY scope of a jurisdiction |
	  | ODRL Agreement | PLCY | An Open Digital Rights Language contract encoding BCBS obligations |
- ## Level 3 — Temporal (TCLK / KHCL)
	- | Term | Code | Description |
	  | ---- | ---- | ---- |
	  | Content Clock | TCLK | Hours–days; code commits, files |
	  | Meta Clock | TCLK | Weeks–months; governance docs |
	  | Organisational Clock | TCLK | Periods; PeriodCodes, fiscal calendars |
	  | Calendar Entry | KHCL | A single day in KHCal format |
	  | Gregorian Season | KHCL | Spring/Summer/Autumn/Winter (solar, NH) |
	  | Jalali Season | KHCL | Bahar/Tabestan/Paeez/Zemestan (solar, Persian) |
	  | Hijri Liturgical Quarter | KHCL | Q1–Q4 (lunar, Islamic) |
	  | Julian Day Number | KHCL | Continuous integer date (JDN 2461210 = 2026-06-18) |
	  | Period Code | PRDC | C12, C13… Singine organisational work periods |
- ## Level 3 — Tools and Platforms
	- | Term | Code | Description |
	  | ---- | ---- | ---- |
	  | Singine | BTRM | Core platform; CLI; contract model; asset code registry |
	  | SilkPage | BTRM | XML/XSLT transformation; DocBook publishing |
	  | Collibra | COLB | Data governance platform; metamodel; Edge |
	  | Databricks | DBRX | Lakehouse platform; Unity Catalog metadata and lineage source |
	  | Snowflake | SNOW | Cloud data warehouse; metadata, policies, and query lineage source |
	  | Platform Sync | SYNC | Governed metadata flow between Databricks, Snowflake, Collibra, Singine, and SilkPage |
	  | KnowYourAI | BTRM | AI risk-tier mapping framework |
	  | NannyML | BTRM | ML model monitoring tool (see [[AI Governance/Tools/NannyML]]) |
	  | Logseq | BTRM | Knowledge graph tool; hosts this graph |
- ## Collibra Data Category Hierarchy (lutino.collibra.com)
	- Standard Collibra data categories (to be enriched from live API once `op` authentication is available):
	- Personal Data
		- Biometric Data
		- Financial Personal Data
		- Health Data
		- Behavioural Data
	- Financial Data
		- Risk Data (directly governed by BCBS 239)
		- Market Data
		- Reference Data
	- Operational Data
		- Process Data
		- Event Data
		- Log Data
	- Metadata
		- Lineage Metadata
		- Governance Metadata
		- Technical Metadata
- ## See Also
	- [[Data & AI Governance]] · [[Asset Codes]] · [[Collibra Operating Model]]
	- [[Data & AI Governance/Platform Sync]] · [[Databricks]] · [[Snowflake]]
	- [[Data & AI Governance/BCBS 239]] · [[Data & AI Governance/DQ Dimensions]]
	- [[Data & AI Governance/KHCal]] · [[Data & AI Governance/Three-Clock Model]]
	- [[Data & AI Governance/Jurisdictions]]
