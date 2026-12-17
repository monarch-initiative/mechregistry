---
id: assaymech
category: Mech
layout: mech_detail
name: AssayMech
description: >-
  AssayMech is a knowledge base of assays for characterizing microbes and for measuring
  critical-materials bioprocessing, biotransformation and bioaccumulation. One record is
  one assay, either an assay concept from METPO, such as the catalase test, or an
  operational assay taken from a cited study. A record states the method, what is measured,
  the readout and the limits of the assay, with a causal graph from the biological or
  chemical endpoint to the signal. An assay concept is not a full protocol, and no record
  asserts a result for an organism.
activity_status: active
maturity: curating
homepage_url: https://culturebotai.github.io/AssayMech/
repository: https://github.com/CultureBotAI/AssayMech
schema_url: https://github.com/CultureBotAI/AssayMech/blob/main/src/assaymech/schema/assaymech.yaml
collection:
  - x-mech-suite
domains:
  - microbiology
  - chemistry and biochemistry
record_type: a microbiological or critical-materials assay
record_count: 12
record_count_date: 2026-12-17
record_count_commit: e0feaa4845d1a0b5735992054098ebb3230ff80f
record_count_source:
  path: data/assays
  pattern: "*.yaml"
record_identifier_policy: A minted CURIE from the assay name, such as AssayMech:catalase-test, with METPO terms attached.
identifier_prefix: AssayMech
ontologies:
  - METPO
data_sources:
  - name: METPO
    url: https://github.com/berkeleybop/metpo
    relation_type: prov:wasDerivedFrom
    description: Seed source for assay concepts, pinned to a commit.
  - name: American Society for Microbiology protocols
    url: https://asm.org/
    relation_type: prov:hadPrimarySource
    description: Methods and detection chemistry for classical tests such as catalase, oxidase and indole.
  - name: PubMed Central
    url: https://pmc.ncbi.nlm.nih.gov/
    relation_type: prov:hadPrimarySource
    description: Studies that supply operational assays.
license:
  id: https://creativecommons.org/licenses/by/4.0/
  label: CC BY 4.0
  spdx_id: CC-BY-4.0
code_license:
  id: https://creativecommons.org/publicdomain/zero/1.0/
  label: CC0 1.0
  spdx_id: CC0-1.0
curation:
  agent_curated: true
  human_review: pull_request
  agents:
    - Codex
  evidence_policy: >-
    Each evidence item names a reference, the claim it supports and a locator within the
    source. Units, controls and protocol parameters are recorded only when a source supports
    them. Missing ones are listed as research gaps.
  validation:
    - schema
    - cross_field
  curation_history: true
features:
  - causal_mechanism_graphs
  - ontology_grounding
  - append_only_history
  - knowledge_gaps
  - static_browser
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
  - id: assaymech.records
    category: RecordCorpus
    name: Assay records
    product_url: https://github.com/CultureBotAI/AssayMech/tree/main/data/assays
    format: yaml
  - id: assaymech.schema
    category: DataModelProduct
    name: AssayMech LinkML schema
    product_url: https://github.com/CultureBotAI/AssayMech/blob/main/src/assaymech/schema/assaymech.yaml
    format: linkml
    compatibility:
      - linkml
      - mech_shared
  - id: assaymech.browser
    category: GraphicalInterface
    name: AssayMech catalogue
    product_url: https://culturebotai.github.io/AssayMech/
    format: html
cross_references:
  - target: dismech
    relation: follows_pattern_of
  - target: cmmmech
    relation: consumes
    description: Critical-materials assays link to the CMMMech mechanism or capability they measure, at a pinned revision.
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
Of 12 records, 6 are METPO assay concepts and 6 are operational assays, as of 2026-12-17.
