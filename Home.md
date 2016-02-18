Welcome to the DECOY wiki!

## Goals, User Stories

ref #3

regression testing comes to mind... though... what tools would be using DECOY as source data in such a way that it would work for regression testing?

```
digraph G {
 rankdir=LR;
	DESynPuf -> PCORnet_CDM  [label="cms_p_etl"];
	DESynPuf -> i2b2 [label="SamTheEagle"];
	i2b2 -> PCORnet_CDM [label="SILHS_etl"];
	DESynPuf -> OMOP [label="OHDSI"];
	OMOP -> PCORnet_CDM;
	i2b2 -> OMOP [label="PEDsNet"];
}
```