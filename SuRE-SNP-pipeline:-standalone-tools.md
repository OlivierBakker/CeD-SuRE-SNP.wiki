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

Creates an excel sheet for a list of variants specified in a VCF annotated with variant id based or bed based annotations. Variants of interest are specified in the input VCF `-i` which is used to extract variant information. This VCF can be sites only to improve speed and memory usage. Variants are assumed to be bi-allelic, but can be SNP or INDEL.

Variant annotations are then added using -v. Region annotations (e.g. peaks etc) are added with -r. To supply a variant or region annotation do as follows. 

`-r <name>=/path/to/region_file.bed` 
or

`-v <name>=/path/to/variant_file.txt`.

`region_file.bed` should have the first 3 columns as standard bed format, the rest should be interpreted dynamically. `variant_file.txt` should contain variant IDs matching the `-i` vcf file on the first column, the rest of the columns should be interpreted dynamically. `<name>` is used to seperate the results in seperate tabs, for instance if you want to annotate multiple GWASs in seperate tabs use `-v GWAS1=/path/gwas1.txt -v GWAS2=/path/gwas2.txt`. To add an annotation to all tabs use the <name> "AllSheets"

To use LD proxies of the variants specified in `-i` to link to the annotations specified in `-v` add the prefix `"UseLd"` to the `<name>`. So for example

`"UseLdAllSheets=my_gwas.txt"` 

would annotate the variants in `-i` with GWAS information from `my_gwas.txt` while using LD proxies. The paramters for the window and LD r2 can be tweaked with the `-ldr, -ldt and -ldw` options.

To restrict analysis to a set of regions use the option `-rf` which accepts a 3 col bed file with the regions of interest.

Note, it is not recommended to input millions of variants in the `-i` VCF as the output is an excel sheet, and this does not handle that well. Use either `-rf` to limit the search space or pre-filter the VCF in `-i` to for instance, only significant variants of interest. Note the `-i` VCF is not used to search for LD proxies, so filtering `-i` will not impact the search for LD proxies.

If `-e` is specified, annotations for closest gene and TSS will be added. This will be appened as the last columns of the sheet. Annotations provided are the ensembl id, gene symbol, gene biotype and the type of SNP overlap (EXON, INTRON, GENE_BODY, CLOSEST_TSS or EXTERNAL). In theory GENE_BODY and EXTERNAL are edge cases that should not occur in a properly formatted ensembl file with transcript information. If transcript information is not available all overlaps will be put as GENE_BODY. It is possible to add any other gene specific information to this file as well (for instance, expression levels), as long as the required columns listed below are present in that order first. 

Depending on the annotation files used, multiple rows for the same variant may be added. For instance, if using eQTL information a single SNP may have multiple eQTL. In this case an extra row is added for each eQTL. If this is undersired behaviour, you can pre-collapse your eQTL file in whatever way you want to ensure there is only one row per variant. Note the eQTL is just an example here, the same goes for any annotation file with non-unique entries.

To keep track of which information stems from the same variant, the ID column is used which represents a unique target from the VCF specified in `-i`

```
 -e,--ensembl <path/to/file>                             (ENSEMBL) genes file, needs to be formatted with the following columns in order.First line is assumed to be the header. Subsequent columns are interpreted as additional annotations Gene stable ID;Gene stable ID version;Transcript stable ID;Gene start (bp);Gene end (bp);Transcript start (bp);Transcript end (bp);Strand;Karyotype band;Gene name;Gene type;Chromosome/scaffold name;<Additional annotations>
 -h,--help                                               Print usage
 -i,--input-vcf <path/to/file>                           Input tabix indexed vcf files with the variants to annotate
 -ldr,--ld-reference <path/to/file>                      VCF, TriTyper or Plink file with reference genotypes
 -ldt,--ld-threshold <<ld threshold>[DEFAULT: 0.8]>      ld threshold to annotate snps with.
 -ldw,--ld-window <<window in bp>[DEFAULT: +-500.000]>   The window (+-) to search for LD proxies and closest TSS
 -o,--output <path/to/output>                            Output prefix
 -r,--region-annot <<name>=<path/to/file>>               3 + n col BED (optionally tabixed with .bgz) with region info to annotate with. Subsequent columns will be interpreted as strings. To annotate all sheets with this file use "AllSheets" as the name
 -rf,--region-filter <path/to/file.bed>                  BED formatted file with regions to include
 -T,--tool <arg>
 -v,--variant-annot <<name>=<path/to/file[.*|.bgz]>>     File with variant info to annotate with. First column must be rsIDs. To annotate all sheets this file use "AllSheets" as the name


```


