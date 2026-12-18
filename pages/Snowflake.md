title:: Snowflake
alias:: Snowflake Data Cloud
asset-code:: SNOW
public:: true

- **Snowflake** is the governed cloud data warehouse in the [[Data & AI Governance]] integration model. Its metadata surface includes accounts, databases, schemas, tables, views, stages, tasks, streams, masking policies, tags, grants, and query lineage.
- ## Collibra Sync Role
	- Collibra ingests Snowflake technical metadata, profiling signals, ownership, classifications, and lineage through Edge/native connectors or staged exports.
	- Governed assets map into [[Collibra Operating Model]] types:
		- Database/schema/table/view -> Data Set (`DSET`)
		- Column -> Attribute (`ATTR`)
		- Masking/tagging/classification policy -> Business Rule (`BRUL`) or Policy (`PLCY`)
		- Quality checks -> Data Quality Rule (`DQRL`)
- ## Singine Role
	- [[Singine]] records asset-code bindings, governance obligations, and BCBS 239 evidence for Snowflake-managed data products.
	- Snowflake sync state should expose `SYNC` events for timeliness, completeness, and consistency checks in [[Data & AI Governance/DQ Dimensions]].
- ## SilkPage Role
	- [[SilkPage]] publishes Snowflake metadata views as DocBook/SKOS/DCAT/Collibra CSV from the same XML source.
- ## See Also
	- [[Data & AI Governance/Platform Sync]]
	- [[Databricks]]
	- [[Collibra Operating Model]]
	- [[Singine]]
	- [[SilkPage]]
