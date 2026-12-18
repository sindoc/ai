title:: Singine
alias:: singine, Singine Platform
asset-code:: SING
public:: true

- **Singine** is the core subscriber management, content engine, and monetisation platform (`~/ws/singine`). It serves as the canonical registry for [[Asset Codes]] and hosts the Python modules that power BCBS 239 compliance modelling, RDF ontologies, and Collibra integration.
- Active organisational period: **C12** — Subscriber Import (Patreon, Ghost, Mailchimp, TinyLetter).
- ## Architecture Layers
	- | Layer | Role | Key files |
	  | ---- | ---- | ---- |
	  | Core Platform | Subscriber data model, import pipeline, deduplication | `singine/src/import/`, `normalize.ts`, `types.ts` |
	  | Python SDK | Contract model, temporal parser, RDF ontology, Collibra translator | `singine/main/singine/` (see Module Map below) |
	  | CLI | `singine` CLI — asset code registry, notebook runner, Collibra sync | entry point via `pyproject.toml` |
	  | Middleware | Adapters: Patreon, Ghost, Mailchimp, TinyLetter | `singine/src/import/adapters/` |
	  | Backend | Import job status, dedup, UTC ISO-8601 timestamping | `index.ts` dispatcher |
- ## Module Map (Python SDK)
	- | Module | Location | Exports |
	  | ---- | ---- | ---- |
	  | `contract_model` | `singine/main/singine/contract_model.py` | `Contract`, `Party`, `Term`, `Commitment`, `Privilege`, `CommitmentStatus`, `PrivilegeStatus`, `TermType` |
	  | `temporal` | `singine/main/singine/temporal.py` | `TemporalParser` — `day#"expr"` operator syntax |
	  | `rdf_ontology` | `singine/main/singine/rdf_ontology.py` | `Namespace` (ODRL, PROV, DCAT, SINGINE, IR2008, TIME), `SingineOWLClass` |
	  | `collibra_translator` | `singine/main/singine/collibra_translator.py` | `CollibraAssetType`, `CollibraRelationType`, `TerritorialScope`, `TerritorialConstraint` |
	  | `fibo_integration` | `singine/main/singine/fibo_integration.py` | FIBO namespace bindings |
	  | `policy` | `singine/main/singine/policy.py` | ODRL policy assembly |
- ## Key Namespaces
	- | Prefix | URI | Purpose |
	  | ---- | ---- | ---- |
	  | `singine` | `http://singine.io/ontology#` | Platform-native terms |
	  | `ir2008` | `http://ir2008.be/engineering#` | IR2008 Belgian engineering initiative |
	  | `odrl` | `http://www.w3.org/ns/odrl/2/` | Open Digital Rights Language |
	  | `prov` | `http://www.w3.org/ns/prov#` | PROV-O provenance |
	  | `dcat` | `http://www.w3.org/ns/dcat#` | Data Catalog vocabulary |
	  | `time` | `http://www.w3.org/2006/time#` | OWL-TIME |
	  | `bcbs` | `https://www.bis.org/publ/bcbs239#` | BCBS 239 (BIS) |
- ## Platform Adapter Interface (C12)
	- All adapters implement `PlatformAdapter` — a pure function: `(rawInput: string | Buffer) → RawSubscriber[]`. Deduplication happens in `normalize.ts`, not inside adapters.
	- Entry point: `singine/src/import/index.ts` (`importSubscribers(platform, input)`)
	- Platform enum values: `PATREON`, `GHOST`, `MAILCHIMP`, `TINYLETTER`
- ## BCBS 239 Integration
	- The notebook `~/ws/singine/main/singine/notebooks/bcbs239-dq-assessment.ipynb` (18 cells) bootstraps all SDK modules and asserts BCBS 239 compliance obligations as ODRL duties. Output: `~/ws/today/bcbs239-certificate-2026-06-18.txt`.
	- Policy IRI: `http://singine.io/ontology#policy/bcbs239-c12-2026-06-18`
	- See [[Data & AI Governance/BCBS 239]] for the full 14-principle mapping.
- ## Platform Sync Integration
	- [[Data & AI Governance/Platform Sync]] uses Singine as the asset-code and obligation registry for [[Databricks]] (`DBRX`) and [[Snowflake]] (`SNOW`) assets imported through [[Collibra Operating Model]].
	- Singine should emit stable DCAT identifiers, ODRL duties, and `SYNC` event records so Collibra, SilkPage, and Logseq can agree on object identity, ownership, lineage, and freshness.
- ## Jurisdictional Namespaces
	- Singine hosts `Namespace.IR2008 = http://ir2008.be/engineering#` in `rdf_ontology.py`, connecting the platform to Belgian regulatory context. See [[Data & AI Governance/Jurisdictions]].
- ## Development Commands
	- From `singine/`:
	- ```bash
	  npm install          # install dependencies
	  npm run dev          # start dev server
	  npm test             # run all tests
	  npm test -- --grep "import"   # run a single test by name pattern
	  npm run lint         # lint + type-check
	  ```
- ## See Also
	- [[SilkPage]] · [[Asset Codes]] · [[Collibra Operating Model]]
	- [[Data & AI Governance/Platform Sync]] · [[Databricks]] · [[Snowflake]]
	- [[Data & AI Governance]] · [[Data & AI Governance/BCBS 239]]
	- [[Data & AI Governance/Jurisdictions]] · [[Data & AI Governance/Three-Clock Model]]
