---
id: ecomech
category: Mech
layout: mech_detail
name: EcoMech
synonyms:
  - Ecological Process Mechanisms Knowledge Base
description: >-
  EcoMech, the Ecological Process Mechanisms Knowledge Base, records how ecosystem processes
  work. One record is one process, such as nitrogen cycling, pollination or wildfire
  succession. A record holds the mechanisms behind the process, the organisms and their roles,
  causal links between steps, the indicators used to measure it, the abiotic, biotic and human
  drivers that change it, and management or restoration actions. Evidence quotes the cited
  paper. It is modeled on DisMech, with ecological processes in place of diseases, and covers
  all organisms, not only microbes.
activity_status: active
maturity: curating
homepage_url: https://diatomsrcool.github.io/ecomech/
repository: https://github.com/diatomsRcool/ecomech
schema_url: https://github.com/diatomsRcool/ecomech/blob/main/src/ecomech/schema/ecomech.yaml
domains:
  - environment
record_type: an ecosystem process
record_count: 28
record_count_date: 2026-12-17
record_count_commit: 06e1bd3fee08ea71fb0551ad7340f5db079f90a2
record_count_source:
  path: kb/processes
  pattern: "*.yaml"
record_identifier_policy: The ENVO or ECOCORE identifier of the process.
ontologies:
  - ENVO
  - ECOCORE
  - GO
  - NCBITaxon
  - PATO
  - CHEBI
  - ECTO
data_sources:
  - name: PubMed
    url: https://pubmed.ncbi.nlm.nih.gov/
    relation_type: prov:hadPrimarySource
    description: Cited literature. Quotes are checked against cached abstracts.
license:
  id: https://opensource.org/license/bsd-3-clause
  label: BSD-3-Clause
  spdx_id: BSD-3-Clause
curation:
  agent_curated: true
  human_review: unknown
  agents:
    - Claude Code
  evidence_policy: >-
    Every mechanism, indicator and driver cites a reference with a verbatim quote, the type of
    study, and whether it supports the claim. Quotes are checked against the cached abstract.
  validation:
    - schema
    - ontology_terms
    - references
  curation_history: false
  curation_guide_url: https://github.com/diatomsRcool/ecomech/blob/main/CONTRIBUTING.md
features:
  - causal_mechanism_graphs
  - evidence_snippets
  - ontology_grounding
  - static_browser
contacts:
  - category: Individual
    label: Anne Thessen
    orcid: 0000-0002-2908-3327
    contact_details:
      - contact_type: github
        value: diatomsRcool
products:
  - id: ecomech.records
    category: RecordCorpus
    name: Ecological process records
    product_url: https://github.com/diatomsRcool/ecomech/tree/main/kb/processes
    format: yaml
  - id: ecomech.modules
    category: RecordCorpus
    name: Mechanism modules
    description: Recurring mechanisms, such as the microbial loop and the redox ladder. These are not counted as records.
    product_url: https://github.com/diatomsRcool/ecomech/tree/main/kb/modules
    format: yaml
  - id: ecomech.schema
    category: DataModelProduct
    name: EcoMech LinkML schema
    product_url: https://github.com/diatomsRcool/ecomech/blob/main/src/ecomech/schema/ecomech.yaml
    format: linkml
    compatibility:
      - linkml
  - id: ecomech.traitmech-mappings
    category: MappingProduct
    name: EcoMech to TraitMech mappings
    description: Links from ecosystem processes to the microbial traits involved in them.
    product_url: https://github.com/diatomsRcool/ecomech/blob/main/mappings/traitmech_xref.tsv
    format: tsv
  - id: ecomech.browser
    category: GraphicalInterface
    name: EcoMech browser
    product_url: https://diatomsrcool.github.io/ecomech/
    format: html
cross_references:
  - target: dismech
    relation: follows_pattern_of
    description: Applies the DisMech model to ecological processes.
  - target: traitmech
    relation: consumes
    description: Organisms in some records carry TraitMech trait ids. TraitMech covers microbial traits and EcoMech the ecosystem processes they take part in.
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
As of 2026-12-17, changes have been committed directly to the main branch and no pull request has
been opened, so the human review gate is recorded as unknown. The contributing guide asks for
pull requests.

Reference validation runs on every push. On 2026-12-17 one of 493 evidence quotes, cited twice
from PMID:12955144 in the root nodule symbiosis record, was not found in its cached abstract.

The records and code share the repository's BSD 3-Clause license. There is no separate data
license.
