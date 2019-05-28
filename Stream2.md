# Inventory of tools and infrastructure for genome data FAIRification #

_This is joint work between the FAIRgenomes project, the Netherlands X-omics initiative and the United against Metabolic Diseases (UMD) project_

## Semantic models and ontologies ##
### For samples ###
- [The experimental factor ontology (EFO)](https://www.ebi.ac.uk/efo)
### For consents / data licenses ###
- [ADA-M](https://github.com/ga4gh/ADA-M)
### For data use conditions ###
- [Data Use Ontology (DUO)](https://www.ebi.ac.uk/ols/ontologies/duo)
### For assays ###
- [The experimental factor ontology (EFO)](https://www.ebi.ac.uk/efo)
- [ISA - Investigation Study Assay framework](https://isa-tools.org)
### For data processing ###
- [EDAM ontology](http://edamontology.org)
- [NGSOnto](https://bioportal.bioontology.org/ontologies/NGSONTO)
### For phenotypes ###
- [Human Phenotype Ontology](https://hpo.jax.org)
### For genomics data ###
- [SWAT4LS paper on annotation of genomic variant data](http://ceur-ws.org/Vol-1546/paper_20.pdf)
- [Semantic mutalyzer](https://github.com/mutalyzer/semantic-mutalyzer)
- Mutalyzer generic variant model (in preparation)
- Hospital IT is using [HL7](https://www.hl7.org/fhir/genomics.html), e.g., Bram Wesselo (LUMC-ICT)
- [Sequence Ontology](http://www.sequenceontology.org)
- [VariO](http://variationontology.org)
- [rVCF for variant interpretation, see Chapter 7](https://www.rug.nl/research/portal/files/51708926/Complete_thesis.pdf)
- [GA4GH genomics data toolkit](https://www.ga4gh.org/genomic-data-toolkit)
- [Reference Sequence Annotation ontology](http://bioportal.bioontology.org/ontologies/RSA)
- [Genome Component ontology](http://bioportal.bioontology.org/ontologies/GCO)
- Paper [Preserving sequence annotations across reference sequences](https://jbiomedsem.biomedcentral.com/articles/10.1186/2041-1480-5-S1-S6)
### For rare diseases ###
- [Online Mendelian Inheritance in Man](https://www.omim.org)
- [Orphanet](https://www.orpha.net)
- [ICD10](https://class.whofic.nl/browser.aspx)
### For genes/transcipts ###
- [HUGO Gene Nomenclature Committee](https://www.genenames.org)
- [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/about/human)
- [Ensembl](https://www.ensembl.org/info/genome/genebuild/genome_annotation.html)
### For models, web databases ###
- [BioSchemas](https://bioschemas.org)
### Maybe compare current data models used in different studies ###
So that we can see if we can align the design?
- [BBMRI-omics MDB schema](https://drive.google.com/drive/folders/1KDNjILVlLT5A5RS-Lrt0-pzxzH4XXj71?usp=sharing)
- Andrew Stubbs has a few 
- [MOLGENIS RD3](https://docs.google.com/document/d/1RfPlX_jeTjGyPiy9DYUSAFqfqZuOZI2EHgwir6w87s8/edit)

## Tooling for FAIRification ##
- [OpenRefine](http://openrefine.org/)
- [FAIRifier and metadata annotator](https://www.dtls.nl/fair-data/find-fair-data-tools/)
- [Biobankconnect](https://www.ncbi.nlm.nih.gov/pubmed/25361575)
- [SORTA](https://www.ncbi.nlm.nih.gov/pubmed/26385205)
- [FAIRDOM](https://fair-dom.org)
- [FAIR Evaluation Services](https://fairsharing.github.io/FAIR-Maturity-FrontEnd/#!/)
- [Cafe Variome](https://www.cafevariome.org)
- [PhenoPackets](http://phenopackets.org/)
- [Mutalyzer](https://mutalyzer.nl)

## Data & tool catalogues ##
- [Dataverse](https://dataverse.nl)
- [OpenPHACTS](http://www.openphactsfoundation.org)
- [bio.tools](https://bio.tools)
- [MOLGENIS Omics Explorer](https://omics-explorer.bbmri.nl)
- [MOLGENIS Variant Catalogue](https://molgenis.org/vkgl)
- Varda full genome variant frequency database (in preparation)

## Workflow systems ##
- Galaxy: MyFAIR analysis
- ~~Taverna~~
- Nextflow
- Snakemake
- WDL/Cromwell

## Collaborative analysis environments ## 
- Digital Research Environment ([Link Radboudumc DRE](https://www.radboudumc.nl/dre))

## Data management
- [iRODS](https://irods.org/)
- LUMC API infrastructure (includes verification of metadata schemas and checksum checks)

## Miscellaneous
- Minutes from last BYOD on genomics data in Utrecht: [GoogleDoc with report](https://docs.google.com/document/d/1taCdDT0OFn8YHWFc9ykZYTB4LDRQnm5xrJhMe5SMm50/edit)
- Report from last BYOD on genomics data in Utrecht: [Report](https://www.dtls.nl/wp-content/uploads/2017/09/BYOD-OncoXL-June-2017-report.pdf)
- [GA4GH clinical and phenotypic data capture](https://www.ga4gh.org/work_stream/clinical-phenotypic-data-capture-2)
- [GA4GH discovery](https://www.ga4gh.org/work_stream/discovery)

# Minutes Teleconferences #
- [2019-05-09](https://github.com/fairgenomes/information/wiki/minutes_2019_05_09)