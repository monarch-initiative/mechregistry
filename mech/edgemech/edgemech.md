---
id: edgemech
category: Mech
layout: mech_detail
name: EdgeMech
description: >-
  EdgeMech is shared infrastructure for the X-Mech suite. It accounts for the edges in
  KG-Microbe releases: where each edge occurrence came from, and whether a review already made
  in another Mech applies to it. It is Mech-like and not a Mech in the full sense, because
  scientific records and decisions stay in the Mechs that own them. Its public browser covers
  a sample of 10,000 edge occurrences, 100 of which carry historical assessments. Those
  assessments are not scientific approval.
activity_status: active
homepage_url: https://culturebotai.github.io/EdgeMech/
repository: https://github.com/CultureBotAI/EdgeMech
schema_url: https://github.com/CultureBotAI/EdgeMech/blob/main/src/edgemech/schema/edgemech.yaml
collection:
  - x-mech-suite
domains:
  - microbiology
record_type: an occurrence of an edge in a KG-Microbe release
data_sources:
  - name: KG-Microbe
    url: https://github.com/Knowledge-Graph-Hub/kg-microbe
    relation_type: prov:wasDerivedFrom
    description: The release edges that are sampled and accounted for.
curation:
  agent_curated: true
  human_review: pull_request
  evidence_policy: >-
    A matching edge or an inherited review is never treated as scientific approval.
    Occurrences without a retained assessment are shown as unassessed.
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
  - id: edgemech.sample
    category: OtherProduct
    name: Edge occurrence sample
    description: Manifest of the 10,000 edge occurrences selected on 2026-11-12.
    product_url: https://github.com/CultureBotAI/EdgeMech/blob/main/artifacts/edge-sample-review-20261112/manifest.jsonl
    format: jsonl
  - id: edgemech.schema
    category: DataModelProduct
    name: EdgeMech routing schema
    description: Which Mech owns which kind of edge. The shared curation schemas live in culturebotai-claw.
    product_url: https://github.com/CultureBotAI/EdgeMech/blob/main/src/edgemech/schema/edgemech.yaml
    format: linkml
    compatibility:
      - linkml
  - id: edgemech.browser
    category: GraphicalInterface
    name: EdgeMech occurrence sample browser
    product_url: https://culturebotai.github.io/EdgeMech/
    format: html
cross_references:
  - target: habitatmech
    relation: consumes
    description: Reads the assertions and review decisions that HabitatMech exports.
  - target: mediaingredientmech
    relation: consumes
    description: Reads the assertions and review decisions that MediaIngredientMech exports.
  - target: taxonmech
    relation: consumes
    description: Reads the assertions and review decisions that TaxonMech exports.
  - target: traitmech
    relation: consumes
    description: Reads the assertions and review decisions that TraitMech exports.
tags:
  - Mech-like
warnings:
  - The repository declares no license as of 2026-12-17.
creation_date: 2026-12-17
last_modified_date: 2026-12-17
---
No record count is given. The full set of edge occurrences is kept outside the repository, and
the 10,000 in the browser are a sample.
