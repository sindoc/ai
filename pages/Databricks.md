title:: Databricks
alias:: Databricks Lakehouse, Databricks Unity Catalog
asset-code:: DBRX
public:: true

- **Databricks** is the governed lakehouse platform in the [[Data & AI Governance]] integration model. Its metadata surface includes Unity Catalog catalogs, schemas, tables, notebooks, jobs, model registry entries, permissions, and lineage events.
- ## Collibra Sync Role
	- Collibra ingests Databricks technical metadata and lineage through Edge/native connectors or exported metadata packages.
	- Governed assets map into [[Collibra Operating Model]] types:
		- Catalog/schema/table/view -> Data Set (`DSET`)
		- Column -> Attribute (`ATTR`)
		- Data quality and access constraints -> Data Quality Rule (`DQRL`) or Business Rule (`BRUL`)
		- Business definitions -> Business Term (`BTRM`)
- ## Singine Role
	- [[Singine]] assigns stable asset codes, resolves ownership/risk obligations, and emits ODRL/DCAT/RDF representations for Databricks-governed assets.
	- Databricks pipeline state should carry `SYNC` events so freshness and lineage can be assessed against [[Data & AI Governance/DQ Dimensions]].
- ## SilkPage Role
	- [[SilkPage]] publishes Databricks metadata views as DocBook/SKOS/DCAT/Collibra CSV from the same XML source.
- ## See Also
	- [[Data & AI Governance/Platform Sync]]
	- [[Snowflake]]
	- [[Collibra Operating Model]]
	- [[Singine]]
	- [[SilkPage]]
