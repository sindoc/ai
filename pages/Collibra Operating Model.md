alias:: Collibra, the Collibra operating model
asset-code:: COLB
public:: true

- **Collibra** is the data governance platform whose operating model defines the five core [[Asset Codes]] that form the base of this graph's type hierarchy.
- The type hierarchy in this graph is an **extension** of Collibra's operating model, not a replacement.
- To import or export concepts to/from Collibra, use the Collibra CSV format. Transformation tools:
	- [[SilkPage]] — file transformation between Markdown, EDN, XML, CSV (Collibra format)
	- [[Singine]] — asset code registry and subscriber/import pipeline
- ## Platform Connectors
	- [[Databricks]] and [[Snowflake]] are governed as source platforms feeding technical metadata, lineage, ownership, classifications, and policy tags into Collibra.
	- [[Data & AI Governance/Platform Sync]] defines the canonical sync route:
		- Databricks Unity Catalog / Snowflake Information Schema -> Collibra import
		- Collibra stewardship -> Singine asset-code and obligation registry
		- Singine/SilkPage XML -> SKOS, DCAT, DocBook, and Collibra CSV projections
- ## See Also
	- [[Asset Codes]]
	- [[Data & AI Governance]]
	- [[Data & AI Governance/Platform Sync]]
	- [[Databricks]]
	- [[Snowflake]]
	- [[Human-AI Relationships Glossary]]
