# WP5: Technical solutions and reference implementations

## Background and scope
This WP aims to harmonize, evaluate and make recommendations for the use of
existing and emerging tools and solutions to support FAIR genomic data capture
workflows with a strong focus on:

- Diagnostic NGS workflows.
- Interoperable variant descriptions.
- Data sharing.


## Milestones
We aim to have three reference implementations at the end of this project.

1. Harmonised NGS workflow.
2. Variant description schema and disambiguation implementation.
3. Integrated data sharing solution for bulk data.

### Milestone: Diagnostic NGS workflow
A harmonised NGS workflow enables us to:

- Give guarantees about the versions of tools and references, as well as the
  parameters used in the primary data analysis.
- Outsource the primary data analysis to other institutes.

In order to achieve aforementioned goals, we focus on fully automated NGS data
analysis workflows where we address the following topics.

- Reproducibility (versioning workflows, components and reference data).
- Standardisation of input metadata (e.g., from LIMS or sequencing providers).
- Standardisation of output metadata for archiving and data sharing purposes.

### Milestone: Variant descriptions
Interoperable and disambiguated variant descriptions in a machine readable
format are a prerequisite for data sharing.

To realise this, we provide a reference implementation consisting of three
parts.

- A schema for *interpretable* variant descriptions.
- A disambiguation procedure.
- A serialisation procedure and format.

### Milestone: Data sharing
Capture and sharing of bulk data is needed for variant interpretation. In order
to calculate variant frequencies accurately, not only variant calls, but also
coverage information needs to be shared. In a parallel project named Varda
(funded by ZonMW), a high performance database is currently under development.
This database is augmenting existing initiatives like the MOLGENIS variant
classification database and the VKGL phenotype description database (in
preparation).

The full potential of this database can be used when sample information is
preserved, but also variant frequency sharing without disclosing privacy
sensitive information is possible by aggregation over phenotype attributes.

In this WP, we provide an API interface to access the central database and we
will develop a reference client implementation for use in automated pipelines.


## Existing initiatives
Data sharing and interoperability:

- VKGL data share working group.
- BBMRI / Health-RI catalogue.
- Beacon and VWData projects.
- MyFAIR; define and track patient informed consents, studies, and patient
  treatments.

Variant descriptions:

- HGVS.
- GA4GH.

## Presentation
The slides to the progress presentation on the reference implementation projects presented at the FAIRgenomes meeting of 06-02-2020 can be found [here](https://docs.google.com/presentation/d/1ZwnAPRcASZi189DhyUaq1Qfw4c01Ctxa/edit#slide=id.p1).
