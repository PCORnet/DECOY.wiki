Welcome to the DECOY wiki!

## Goals, User Stories

ref #3

regression testing comes to mind... though... what tools would be using DECOY as source data in such a way that it would work for regression testing?

### ETL cross-checking

One group is ETL from [DE-SynPUF CMS data](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DE_Syn_PUF.html) to PCORnet CDM. Meanwhile, the OMOP/OHDSI community has developed a [conversion from DE-SynPUF to OMOP CDM](http://www.ltscomputingllc.com/product/synpuf-1k-dataset-cdmv5-format/) and are working on [OMOP to PCORNet CDM](https://github.com/OHDSI/OMOPV4_PCORNetV1_ETL). Do they produce the same thing?

![ETL diagram](http://g.gravizo.com/g?
digraph G {
 rankdir=LR;
	DESynPuf -> PCORnet_CDM  [label="cms_p_etl"];
	DESynPuf -> i2b2 [label="SamTheEagle"];
	i2b2 -> PCORnet_CDM [label="SILHS_etl"];
	DESynPuf -> OMOP [label="OHDSI"];
	OMOP -> PCORnet_CDM;
	i2b2 -> OMOP [label="PEDsNet"];
}
)

DECOY should supplement DESynPuf with labs and such.
