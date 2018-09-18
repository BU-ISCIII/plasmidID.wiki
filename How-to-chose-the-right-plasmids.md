## Summary table

After running plasmidID on one or many samples, you can execute the next command:

```bash
summary_table.sh GROUP_FOLDER
```

A folder named 00_summary, with a **summary table in TSV format** is generated. This table includes extended information such accession number, length, species, description, how many samples within the group have the same plasmid and the percentage of length covered.

## Summary image



## Choosing the plasmids in *Salmonella enterica* subsp. enterica serovar Typhi str. CT18 [(ASM19599v1)](https://www.ncbi.nlm.nih.gov/assembly/GCF_000195995.1):

PlasmidID was executed on simulated reads using this sample. Parameters were 90% coverage and 90% clustering.
The summary table was opened and ordered by descending order of coverage percentage, resulting in this table:

| AC_Number | Length | Species | Description | SEN | 
| :--- | --- | --- | --- | --- | 
| NZ_LT904874.1 | 2090|  Salmonella enterica |  subsp. enterica serovar Typhi strain ERL11909 genome assembly plasmid: 3| 100| 
| NC_003385.1 | 106516|  Salmonella enterica |  subsp. enterica serovar Typhi str. CT18 plasmid pHCM2 | 99.8498| 
| NZ_LT904880.1 | 106516|  Salmonella enterica |  subsp. enterica serovar Typhi strain ty3-193 genome assembly plasmid: 3| 99.8498| 
| NZ_LT883154.1 | 106706|  Salmonella enterica |  subsp. enterica serovar Typhi strain ERL12148 genome assembly plasmid: 2| 99.5155| 
| NZ_LT904895.1 | 106704|  Salmonella enterica |  subsp. enterica serovar Typhi strain ERL12960 genome assembly plasmid: 2| 99.4836| 
| NZ_LT904853.1 | 106704|  Salmonella enterica |  subsp. enterica serovar Typhi strain TY585 genome assembly plasmid: 2| 99.3384| 
| NC_003384.1 | 218160|  Salmonella enterica |  subsp. enterica serovar Typhi str. CT18 plasmid pHCM1 | 98.667| 
| NC_013365.1 | 204604|  Escherichia coli |  O111:H- str. 11128 plasmid pO111_1 DNA | 96.8637| 
| K00826.1 | 4012|  Escherichia coli |  plasmid pCM959 | 95.8126| 
| NC_009981.1 | 208409|  Salmonella enterica |  subsp. enterica serovar Choleraesuis plasmid pMAK1 | 92.5713| 
| NC_002305.1 | 180461|  Salmonella typhi |  plasmid R27 | 90.8113| 

In this table we can see all plasmids in the database that were **covered more than 90%** and **clustered by an homology of 90%**. In that case there were **11 plasmids**.