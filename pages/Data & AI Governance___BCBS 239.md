title:: Data & AI Governance/BCBS 239
alias:: BCBS 239, Basel Committee 239
asset-code:: BCBS
public:: true

- **BCBS 239** — *Principles for effective risk data aggregation and risk reporting* — is a regulatory framework published by the **Bank for International Settlements (BIS)** / Basel Committee on Banking Supervision on **2013-01-07**. It defines 14 principles that apply to G-SIBs (Global Systemically Important Banks) and, by alignment, to any data governance platform operating in the financial sector.
- Within the [[Data & AI Governance]] umbrella, BCBS 239 provides the regulatory skeleton to which [[Data & AI Governance/DQ Dimensions|11 DQ dimensions]] are mapped as operational compliance obligations.
- ## 14 Principles
	- ### Governance and Infrastructure (P1–P2)
		- | Principle | Name | DQ Dimension | Score (2026-06-18) |
		  | ---- | ---- | ---- | ---- |
		  | P1 | Governance | DQ-11 Credibility | MEDIUM |
		  | P2 | Data Architecture & IT Infrastructure | DQ-09 Accessibility | MEDIUM |
	- ### Risk Data Aggregation Capabilities (P3–P6)
		- | Principle | Name | DQ Dimension(s) | Score |
		  | ---- | ---- | ---- | ---- |
		  | P3 | Accuracy and Integrity | DQ-02 Uniqueness · DQ-06 Consistency · DQ-07 Integrity | **LOW / LOW / MEDIUM** |
		  | P4 | Completeness | DQ-01 Completeness | MEDIUM |
		  | P5 | Timeliness | DQ-03 Timeliness | **LOW-MEDIUM** |
		  | P6 | Adaptability | DQ-08 Conformity | MEDIUM |
	- ### Risk Reporting Practices (P7–P11)
		- | Principle | Name | DQ Dimension | Score |
		  | ---- | ---- | ---- | ---- |
		  | P7 | Accuracy (reporting) | DQ-05 Accuracy | MEDIUM |
		  | P8 | Comprehensiveness | DQ-10 Relevance | MEDIUM |
		  | P9 | Clarity and Usefulness | DQ-04 Validity | MEDIUM |
		  | P10 | Frequency | DQ-03 Timeliness (cadence) | **LOW-MEDIUM** |
		  | P11 | Distribution | DQ-09 Accessibility | MEDIUM |
	- ### Supervisory Review (P12–P14)
		- | Principle | Name | Implementation |
		  | ---- | ---- | ---- |
		  | P12 | Supervisory Review | [[Collibra Operating Model]] governance cadence; weekly BACKLOG review |
		  | P13 | Remedial Actions | Commitments in `bcbs239-dq-assessment.ipynb` Cell 11 |
		  | P14 | Home/Host Cooperation | [[Data & AI Governance/Jurisdictions]] — IR2008 Belgium ↔ BIS global mediated via `TerritorialScope` in `collibra_translator.py` |
- ## Contractual Parties
	- **Assigner**: Singine Data Governance Platform (owned by Sina K. Heshmati)
	- **Assignee**: Bank for International Settlements (Basel, Switzerland)
	- **Beneficiary**: Central Bank Network — C12 models covering almost all central banks, aligned with Basel III authors
	- ODRL policy IRI: `http://singine.io/ontology#policy/bcbs239-c12-2026-06-18`
- ## Open Obligations (as of 2026-06-18)
	- | Commitment | Status | Due |
	  | ---- | ---- | ---- |
	  | Eliminate td/ duplicate records (DQ-02) | DUE | 2026-06-19 |
	  | Commit mule/silkpage unstaged changes (DQ-06) | DUE | 2026-06-19 |
	  | Update BACKLOG.md — 84 days stale (DQ-05) | DUE | 2026-06-25 |
	  | Weekly BACKLOG review cadence (P12) | PENDING | 2026-06-25 |
	  | Populate `~/ws/today/metamodel/` (DQ-07) | PENDING | 2026-07-01 |
- ## Reference
	- BIS document: https://www.bis.org/publ/bcbs239.htm
	- Published: 2013-01-07 | Revised: 2016-03 (progress report)
	- Notebook: `~/ws/singine/main/singine/notebooks/bcbs239-dq-assessment.ipynb`
	- SilkPage template: `~/ws/silkpage/main/silkpage/templates/singine-bcbs239-notebook.xml`
- ## See Also
	- [[Data & AI Governance]] · [[Data & AI Governance/DQ Dimensions]] · [[Data & AI Governance/Jurisdictions]]
