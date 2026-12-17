---
id: gapmech
category: Mech
layout: mech_detail
name: GapMech
description: >-
  GapMech is a knowledge base, not yet populated, for open research questions that cut across
  the Mechs of the X-Mech suite. One record will be one knowledge gap, with cited evidence
  quoted verbatim. Gaps already recorded in the individual Mechs are collected in a separate
  page, the CultureBotAI knowledge-gap browser.
activity_status: active
homepage_url: https://culturebotai.github.io/GapMech/
repository: https://github.com/CultureBotAI/GapMech
schema_url: https://github.com/CultureBotAI/GapMech/blob/main/src/gapmech/schema/gapmech.yaml
collection:
  - x-mech-suite
domains:
  - general
record_type: a knowledge gap
record_count: 0
record_count_date: 2026-12-17
record_count_commit: a9feb35f66ed54632888cafc9c866ff42bb442d8
record_count_source:
  path: data/knowledge_gaps
  pattern: "*.yaml"
record_identifier_policy: A stable identifier from a source when one names the gap uniquely, otherwise a minted CURIE of the form gapmech:UUID.
identifier_prefix: gapmech
ontologies:
  - GO
  - CHEBI
  - NCBITaxon
license:
  id: https://creativecommons.org/licenses/by/4.0/
  label: CC BY 4.0
  spdx_id: CC-BY-4.0
code_license:
  id: https://opensource.org/license/bsd-3-clause
  label: BSD-3-Clause
  spdx_id: BSD-3-Clause
curation:
  agent_curated: true
  human_review: pull_request
  agents:
    - Claude Code
  evidence_policy: >-
    Every claim cites a source with a verbatim quote, which a validator checks against the
    cached source text.
  validation:
    - schema
    - ontology_terms
    - references
  curation_history: true
  curation_guide_url: https://github.com/CultureBotAI/GapMech/blob/main/docs/CURATION.md
contacts:
  - category: Organization
    label: CultureBotAI
    contact_details:
      - contact_type: github
        value: CultureBotAI
  - category: Individual
    label: Marcin P. Joachimiak
    orcid: 0000-0001-8175-045X
    contact_details:
      - contact_type: email
        value: mjoachimiak@lbl.gov
      - contact_type: github
        value: realmarcin
products:
  - id: gapmech.records
    category: RecordCorpus
    name: Knowledge gap records
    product_url: https://github.com/CultureBotAI/GapMech/tree/main/data/knowledge_gaps
    format: yaml
  - id: gapmech.schema
    category: DataModelProduct
    name: GapMech LinkML schema
    product_url: https://github.com/CultureBotAI/GapMech/blob/main/src/gapmech/schema/gapmech.yaml
    format: linkml
    compatibility:
      - linkml
      - mech_shared
  - id: gapmech.browser
    category: GraphicalInterface
    name: GapMech record browser
    product_url: https://culturebotai.github.io/GapMech/records/
    format: html
  - id: gapmech.docs
    category: DocumentationProduct
    name: GapMech documentation
    product_url: https://culturebotai.github.io/GapMech/
    format: html
cross_references:
  - target: dismech
    relation: follows_pattern_of
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
GapMech holds no records as of 2026-12-17. It was created with
[mechmaker](https://github.com/monarch-initiative/mechmaker), and parts of its domain model are
still to be written. The suite page lists it as outside the fleet manifest. The
[knowledge-gap browser](https://culturebotai.github.io/knowledge-gaps/) covers gaps recorded in
the other Mechs.
