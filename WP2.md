# FAIR (meta)data schema: from sample to data


## Background and scope
This WP will provide (meta)data schemas to promote FAIR (meta)data description of the data generation process from sample to data. More specifically, we will provide sufficient computer-readable (meta)data on multiple layers to inform systems and humans if and how sharing and additional analyses are allowed: sample specifications, lab procedures, diagnostics and clinical context in relation to NGS. 

Once this is done, we can address questions such as: from which individual(s) do the data originate? What phenotypes did this individual expose? who performed research or diagnostics on it and why? who was and is
now responsible? What is the clinical context for obtaining this sample? Which tissue was sampled under which conditions? How was the sample processed in the wet lab (type of sequencing, machine and sample prep chemistry used, quality measures applied) and dry lab (software versions and databases used for mapping, alignment, variant calling, annotation, prioritization)? What were the outcomes, reports or other results from previous analyses performed on the data? Together with WP4 the connection with a (dynamic, machine readable) consent will be assessed and defined which (meta)data is needed to decide who is allowed to take which action with the data.

### Relevant tools

#### Patient Phenotypes


HPO, ICD10, ORDO, HL7-FHIR (HIS), Phenopackets, SNOMED-CT, UMLS

#### Samples


SnowMed EFO; LOINC; SNOMED-CT

#### Assays


EFO, ISA

#### Data Processing


EDAM; NGSOnto

#### Similar initiatives
* [GA4GH](https://www.ga4gh.org/)
* [EJP-RD](https://www.ejprarediseases.org)
* [Solve-RD](http://solve-rd.eu/)
* [FAIRsharing.org](https://fairsharing.org/)
* [BioSchemas](https://bioschemas.org/)
* [BioPortal](https://bioportal.bioontology.org/)
   * [NGSOnto](https://bioportal.bioontology.org/ontologies/NGSONTO)
   * [Sequence Ontology](https://bioportal.bioontology.org/ontologies/SEQ)
* [Personal Health Train](https://www.dtls.nl/fair-data/personal-health-train/)
* [PhenoPackets](http://phenopackets.org/)
* [MOLGENIS suite](https://bio.tools/molgenis)
* [Fair Data Point](https://github.com/FAIRDataTeam/FAIRDataPoint-Spec) 


## Milestones
1. **Detailed overview** of the current 'sample to data' process
2. **Step-by-step description of (meta)data** used to capture key information in current demonstrator projects and envisioned NGS data flow situation
3. **Guideline for NGS data producers** which meta data resources should be incorporated into existing workflows to reach a higher FAIRness
4. **Evaluation** of feasibility and pilot implementation of this guideline in practice for multiple partners to recommend next steps to increase uptake and FAIR compliance across partners and globally

## Team
**WP Lead:** Peter-Bram 't Hoen (RadboudUMC)

**WP Members:** Gurnoor Singh (RadboudUMC), Morris Swertz (UMCG), Joeri van der Velde (UMCG), Marielle van Gijn (UMCG)

possible participants
* Nienke van der Stoep (LUMC)
* Lieneke Steeghs (Radboudumc)
* Lisenka Vissers (Radboudumc)
* Marcel Nelen (Radboudumc)
* Stefan Willems (UMCU, PALGA)
* Marco Roos (LUMC)
* Rajaram Kaliyaperumal (LUMC)
* Geert Frederix (UMCU)
* Jeroen Laros (LUMC)
* Leon Mei (LUMC)
* Daoud Sie (VUMC)
* Andrew Stubbs (ErasmusMC)
* Saskia Hiltemann (ErasmusMC)
* Katy Wolstencroft (UL-LIACS)
* Erik van Iperen (AMC)
* Folkert Asselbergs (UMCU)
* Joris van Montfrans (UMCU)
* Rolf Sijmons (UMCG)
* Wendy van Zelst (Radbdoudumc)
* Jeroen van Reeuwijk Radboudumc) 
* Mateusz Kuzak (DTL, organise BYOD)
-->
## References 

## Discussion about similar initiatives 

### For Phenotypic data collections

#### Human Phenotype Ontology
* The Human Phenotype Ontology (HPO) provides a standardized vocabulary of phenotypic abnormalities encountered in human disease.
* HPO currently contains over 13,000 terms and over 156,000 annotations to hereditary diseases. 
* [Overview of tools using HPO](https://hpo.jax.org/app/tools/overview)


#### Phenopackets 
**github:** https://github.com/phenopackets
##### Pros
* A PhenoPacket links detailed phenotype descriptions with disease, patient, and genetic information, enabling clinicians, biologists, and disease and drug researchers to build more complete models of disease. 
** phenotypic abnormalities a disease in diseased state
 ** patient information, for example details about age, sex, onset, and evidence.
* Phenopackets are represented in PXF (Phenotype exchange format) files. May be encoded in JSON or YML. 
* Phenopackets uses standard Ontologies likes....
     * HPO
* Example for bladder cancer (https://github.com/phenopackets/phenopacket-schema/blob/master/docs/cancer-example.rst)

##### Cons


#### [SNOMEDCT](https://bioportal.bioontology.org/ontologies/SNOMEDCT/?p=summary) 
##### Pros
* https://www.ncbi.nlm.nih.gov/pubmed/30157499


##### Cons


### For data access 
#### (G4GH) Data use Ontology (DUO)

The (GA4GH) Data Use Ontology (DUO) includes terms describing data use conditions, particularly for research data in the health/clinical/biomedical domain.

* https://www.ebi.ac.uk/ols/ontologies/duo | http://purl.obolibrary.org/obo/duo.owl
* DUO is an ontology which represent data use conditions. It allows to semantically tag datasets with restriction about their usage, making them discoverable automatically based on the authorization level of users, or intended usage.

#### ADAM



## For assay sampling 
#### Experimental Factor Ontology (EFO) 
* The scope of EFO is to support the annotation, analysis and visualization of data handled by many groups at the EBI and as the core ontology for Open Targets. EFO is developed by the EMBL-EBI Samples, Phenotypes and Ontologies Team (SPOT). We also add terms for external users when requested.


#### ISA-tools https://isa-tools.org/ 
* Open source ISA framework and tools help to manage an increasingly diverse set of life science, environmental and biomedical experiments that employing one or a combination of technologies.