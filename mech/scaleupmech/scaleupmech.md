---
id: scaleupmech
category: Mech
layout: mech_detail
name: ScaleupMech
description: >-
  ScaleupMech is a knowledge base, not yet populated, for evidence on what happens when a
  microbial cultivation moves between scales. One record will be one scale-transfer study of
  an organism or strain, covering titer, rate and yield, oxygen transfer, scale-down models and
  media at scale. The schema keeps reported measurements apart from model predictions, and
  keeps the units, basis and limits on comparison that the source gives. It links to
  Project PISCES process flowsheets but never copies them.
activity_status: active
homepage_url: https://culturebotai.github.io/ScaleupMech/
repository: https://github.com/CultureBotAI/ScaleupMech
schema_url: https://github.com/CultureBotAI/ScaleupMech/blob/main/src/scaleupmech/schema/scaleupmech.yaml
collection:
  - x-mech-suite
domains:
  - microbiology
record_type: evidence on an organism or strain across cultivation scales
record_count: 0
record_count_date: 2026-12-17
record_count_commit: 9152d1bca15f2f15419a2c59ff51b1cd0f6880c8
record_count_source:
  path: data/scale_transfers
  pattern: "*.yaml"
record_identifier_policy: A minted CURIE in the ScaleupMech namespace.
identifier_prefix: ScaleupMech
ontologies:
  - NCBITaxon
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
  evidence_policy: >-
    Quantities, units and bases are kept as reported, with no new conversions or inferred
    results. Missing values, strain information and unsupported comparisons are recorded as
    gaps.
  validation:
    - schema
    - cross_field
  curation_history: true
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
  - id: scaleupmech.records
    category: RecordCorpus
    name: Scale-transfer records
    product_url: https://github.com/CultureBotAI/ScaleupMech/tree/main/data/scale_transfers
    format: yaml
  - id: scaleupmech.schema
    category: DataModelProduct
    name: ScaleupMech LinkML schema
    product_url: https://github.com/CultureBotAI/ScaleupMech/blob/main/src/scaleupmech/schema/scaleupmech.yaml
    format: linkml
    compatibility:
      - linkml
      - mech_shared
  - id: scaleupmech.site
    category: DocumentationProduct
    name: ScaleupMech project site
    product_url: https://culturebotai.github.io/ScaleupMech/
    format: html
cross_references:
  - target: dismech
    relation: follows_pattern_of
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
ScaleupMech holds no records as of 2026-12-17. The schema, validation and project site are in
place, and the first records are in open pull requests. The suite page lists it as outside the
fleet manifest.
