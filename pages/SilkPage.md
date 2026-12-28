title:: SilkPage
alias:: silkpage, SilkPage Builder
asset-code:: SILK
public:: true

- **SilkPage** is an XML/XSLT page-and-site builder (`~/ws/silkpage`). It transforms structured XML source files into four distinct output formats (DocBook, SKOS, DCAT, Calendar), enabling a single source of truth to publish to different consumers: documentation, knowledge graphs, data catalogues, and temporal views.
- Production site: `silkpage.markupware.com`
- Development site: `dev.silkpage.markupware.com`
- ## Transformation Pipeline
	- ```
	  Source XML (~/ws/silkpage/.../src/xml/en/)
	      ↓ XSLT 2.0 stylesheet
	  ┌─────────────┬──────────────┬─────────────┬───────────────┐
	  │  DocBook    │    SKOS      │    DCAT     │   Calendar    │
	  │  (HTML/PDF) │  (RDF/XML)   │  (RDF/XML)  │  (XML dates)  │
	  └─────────────┴──────────────┴─────────────┴───────────────┘
	  ```
- ## Four Output Modes
	- | Mode | Parameter | Output | Consumer |
	  | ---- | ---- | ---- | ---- |
	  | `docbook` | `mode=docbook` | DocBook `<db:section>` + HTML | Documentation, PDF |
	  | `skos` | `mode=skos` | RDF/XML `skos:ConceptScheme` | Collibra, Logseq import |
	  | `dcat` | `mode=dcat` | RDF/XML `dcat:Catalog` + `dcat:Dataset` | Data catalogue |
	  | `calendar` | `mode=calendar` | Structured XML (KHCal season/period elements) | Temporal governance |
- ## `<webpage>` Source Format
	- SilkPage pages use a lightweight `<webpage>` XML format — not raw DocBook. The XSLT layer handles DocBook rendering from this format.
	- ```xml
	  <webpage xmlns="http://silkpage.markupware.com/ns/1.0">
	    <head>
	      <title>Page Title</title>
	      <summary>Short abstract</summary>
	    </head>
	    <para>Body paragraph text.</para>
	    <section title="Section Heading">
	      <para>Section content.</para>
	    </section>
	    <olink targetptr="other-page">Link text</olink>
	  </webpage>
	  ```
- ## Key Templates
	- | Template | Location | Purpose |
	  | ---- | ---- | ---- |
	  | `singine-bcbs239-notebook.xml` | `silkpage/main/silkpage/templates/` | XSLT 2.0; 4 named templates; BCBS 239 + DQ + KHCal |
	  | `layout.xml` | `www/silkpage.markupware.com/src/xml/en/` | TOC and site navigation |
	  | `index.xml` | `www/silkpage.markupware.com/src/xml/en/` | Site home page |
- ## dev.silkpage.markupware.com
	- The dev site is at `~/ws/silkpage/main/silkpage/www/dev.silkpage.markupware.com/`.
	- XML source tree: `src/xml/en/` → bootstrapped with `layout.xml`, `index.xml`, and the Data & AI Governance topic page:
		- `src/xml/en/topic/data-governance/data-and-ai-governance/index.xml`
	- This is the canonical published form of the [[Data & AI Governance]] hub: empirical DQ data, BCBS 239 compliance table, taxonomy, Collibra data categories, and SVG radar graphs.
- ## Integration with Singine
	- [[Singine]]'s Python SDK can call SilkPage via the `policy.py` / `rdf_ontology.py` pipeline to emit SKOS or DCAT projections from contract model objects. The BCBS 239 notebook (cell 15) uses `xml.etree.ElementTree` to write SilkPage-compatible XML directly.
	- Output: `~/ws/today/singine-bcbs239-notebook-output.xml`
- ## File Transformation Targets
	- From Logseq `.md` → EDN → XML → Collibra CSV. SilkPage handles the XML-to-CSV step via its `collibra` output mode (available when paired with [[Singine]] CLI `singine collibra ...`).
- ## Platform Sync Outputs
	- [[Data & AI Governance/Platform Sync]] uses SilkPage to publish [[Databricks]] and [[Snowflake]] metadata projections from one XML source into:
		- SKOS concepts for Collibra vocabulary alignment
		- DCAT datasets for catalogue registration
		- DocBook documentation for steward review
		- Collibra CSV for re-import or reconciliation
- ## See Also
	- [[Singine]] · [[Asset Codes]] · [[Collibra Operating Model]]
	- [[Data & AI Governance/Platform Sync]] · [[Databricks]] · [[Snowflake]]
	- [[Data & AI Governance]] · [[Data & AI Governance/BCBS 239]]
	- [[Data & AI Governance/KHCal]] · [[Data & AI Governance/Three-Clock Model]]
