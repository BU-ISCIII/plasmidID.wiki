## Summary table

After running plasmidID on one or many samples, you can execute the next command:

```bash
summary_table.sh GROUP_FOLDER
```

A folder named 00_summary, with a **summary table in TSV format** is generated. This table includes extended information such accession number, length, species, description, how many samples within the group have the same plasmid and the percentage of length covered.

## Summary image

PlasmidID outputs a summary image inside images folder. This image shows all plasmids that matched user threshold, by default 90% of its length covered and clustered by 90% of identity.

The aim of this summary image, 