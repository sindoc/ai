title:: Data & AI Governance/Platform Sync
alias:: DAIG Platform Sync, Databricks Snowflake Collibra sync
asset-code:: SYNC
public:: true

- **Platform Sync** is the governed integration route that keeps [[Databricks]] and [[Snowflake]] metadata aligned through [[Collibra Operating Model]], [[SilkPage]], and [[Singine]].
- ## Canonical Flow
	- ```text
	  Databricks Unity Catalog ─┐
	                            ├─> Collibra Edge / metadata import
	  Snowflake Information Schema ┘
	                              -> Collibra Operating Model
	                              -> Singine asset-code and obligation registry
	                              -> SilkPage XML/SKOS/DCAT/CSV publication
	                              -> Logseq knowledge graph / downstream catalogues
	  ```
- ## Synchronisation Contract
	- | Step | Owner | Output | Control |
	  | ---- | ---- | ---- | ---- |
	  | Extract | Databricks / Snowflake connector | Technical metadata, lineage, classifications | `SYNC` event with source timestamp |
	  | Govern | Collibra | Business terms, data sets, attributes, rules | Stewardship workflow and approval state |
	  | Register | Singine | Asset codes, ODRL duties, DCAT identifiers | Stable identifiers and BCBS 239 obligations |
	  | Publish | SilkPage | DocBook, SKOS, DCAT, Collibra CSV | Reproducible XML/XSLT projection |
	  | Observe | Data & AI Governance | DQ score, backlog, freshness | [[Data & AI Governance/DQ Dimensions]] |
- ## Minimum Metadata
	- Source system (`DBRX` or `SNOW`)
	- Native object path and object type
	- Collibra asset UUID or import key
	- Singine asset code
	- Owner/steward
	- Classification and policy tags
	- Lineage upstream/downstream links
	- Last extracted, last governed, and last published timestamps
- ## DQ Controls
	- **Completeness**: every production table/view has a Collibra asset and Singine code.
	- **Uniqueness**: each native object maps to exactly one Collibra import key and one active Singine asset-code binding.
	- **Timeliness**: sync events expose extraction and publication timestamps.
	- **Consistency**: Collibra, SilkPage, and Logseq projections agree on names, owners, codes, and lineage.
	- **Integrity**: parent/child paths and lineage edges remain valid after renames or migrations.
- ## See Also
	- [[Data & AI Governance]]
	- [[Databricks]]
	- [[Snowflake]]
	- [[Collibra Operating Model]]
	- [[Singine]]
	- [[SilkPage]]
