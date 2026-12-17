---
id: cofactormech
category: Mech
layout: mech_detail
name: CofactorMech
description: >-
  CofactorMech is a knowledge base of enzyme cofactors from microbes and non-plant
  eukaryotic model organisms. One record is one chemical species acting as a coenzyme,
  prosthetic group or metal ion, identified by ChEBI. Records link to the media ingredients
  that supply the cofactor, the pathways that make or use it and the proteins that require
  it, and most carry causal graphs. Vitamin precursors and metal salts are kept distinct
  from the active species they can supply, and a supply link does not establish uptake or
  bioavailability.
activity_status: active
maturity: curating
homepage_url: https://culturebotai.github.io/CofactorMech/
repository: https://github.com/CultureBotAI/CofactorMech
schema_url: https://github.com/CultureBotAI/CofactorMech/blob/main/src/cofactormech/schema/cofactormech.yaml
collection:
  - x-mech-suite
domains:
  - microbiology
  - chemistry and biochemistry
record_type: an enzyme cofactor
record_count: 122
record_count_date: 2026-12-17
record_count_commit: 1919112e8b8a824d370def41ea549f67349aca0f
record_count_source:
  path: data/cofactors
  pattern: "*.yaml"
record_identifier_policy: A minted CURIE from the cofactor name, such as CofactorMech:adenosylcobalamin, with a ChEBI identifier attached.
identifier_prefix: CofactorMech
ontologies:
  - CHEBI
  - UniProt
  - EC
  - RHEA
  - ECO
data_sources:
  - name: ChEBI
    url: https://www.ebi.ac.uk/chebi/
    relation_type: prov:hadPrimarySource
    description: Chemical identity and cofactor role of each record.
  - name: UniProt
    url: https://www.uniprot.org/
    relation_type: prov:hadPrimarySource
    description: Cofactor annotations on named example enzymes.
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
    - Antigravity
    - Codex
  evidence_policy: >-
    Each evidence item names a reference, the claim it supports and a locator within the
    source. Links to other Mechs are pinned to a commit and recorded only when the target and
    relation have been verified, except ingredient links, which are marked provisional. A
    missing match is a research gap.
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
  - id: cofactormech.records
    category: RecordCorpus
    name: Cofactor records
    product_url: https://github.com/CultureBotAI/CofactorMech/tree/main/data/cofactors
    format: yaml
  - id: cofactormech.schema
    category: DataModelProduct
    name: CofactorMech LinkML schema
    product_url: https://github.com/CultureBotAI/CofactorMech/blob/main/src/cofactormech/schema/cofactormech.yaml
    format: linkml
    compatibility:
      - linkml
      - mech_shared
  - id: cofactormech.browser
    category: GraphicalInterface
    name: CofactorMech catalogue
    product_url: https://culturebotai.github.io/CofactorMech/
    format: html
cross_references:
  - target: dismech
    relation: follows_pattern_of
  - target: mediaingredientmech
    relation: consumes
    description: Links cofactors to the ingredients that supply them or their precursors. These links are provisional until MediaIngredientMech has stable identifiers.
  - target: pathwaymech
    relation: consumes
    description: Links cofactors to the pathways that produce or use them.
  - target: proteintraitsmech
    relation: consumes
    description: Links cofactors to the cofactor-requirement traits and enzyme classes that need them.
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
Of 122 records, 116 carry at least one causal graph as of 2026-12-17. Categories overlap: 81
prosthetic groups, 30 coenzymes and 16 metal ions.
