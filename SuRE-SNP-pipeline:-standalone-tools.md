# Standalone tools

There are a couple of tools implemented that are perhaps useful outside the scope of the pipeline. These are detailed in this section. They are implemented in the standalone java package `IPCR-tools`. To install make sure you have java 8+ installed and have the jar file. I attempt to keep the binary up to date [here], but for the latest version you may have to build the project from source. This can be done through gradle by running the task `fatJar` to create the standalone jar file.

Usage of the jar is as follows:
`java -Xmx16G -Xms16G -jar IPCR-tools.jar -T <tool type> <tool args>`

The options for each tool type are detailed for each tool below. Note that different tools have different memory requirements, the 16G is just an indication.

## GenomicRegionEnrichment
Calculate if a set of genomic regions (query) is enriched for overlapping another set of genomic regions (reference). Significance is determined based on permutations. For each permutation a set of random peaks will be generated that match `query` in size and length of fragments and used to overlap with `reference`. This is done `--nperm` times, the resulting distribution of overlapping counts is used to calculate the enrichment of the true overlap. 

```
-q,  --query-file <path/to/file>        The bed file you want to enrich BUILD37!!!! (can patch to B38 as well but will need to do an update)

-r, --reference-file <path/to/file>     The bed file(s) you want to check against BUILD37!!!!, can be specified multiple times for different databases (i think)

-rt, --reference-type <type>            Determines the type of files provided. 
                                        THREE_COL; all the records are read as being from the same database.
                                        FOUR_COL; the records are split into databases depending on the value in an additional collum.          
                                        THREE_COL can contained mixed filetypes as long as the first three columns are BED.
                                        FOUR_COL needs the column number in all files provided to be the same.
                                        If the type is FOUR_COL the database name from -r is added to the string in the split column.

-f, --restrict-analysis-to-region       Optional bed file to only analyze the regions specified in it, otherwise is genome wide

-p, --nperm	<# permutations>        The number of permutations 10k by default. The tool will generate nperm sets of peaks of the size
                                        of query. So if the query has 250 peaks and nperm is 1000 a thousand sets of 250 randomly selected
                                        peaks will be generated. Random peaks are matched in length to those in query.

-o, --output <path/to/output>           The name of the output file

-tchr, --trim-chr-from-contig           Should the preceding 'chr' be removed from the chromosome id's when reading the bed files.
```

***

## CreateExcel: Fine-map SNPs based on dynamically provided information

