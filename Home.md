# Introduction
Welcome to the CeD-SuRE-SNP wiki! Here I will outline the steps we applied to convert multiplexed SuRE data to an analyzable format.

The pipeline runs in two stages. First the expression data of the barcodes is processed into counts. In the pipeline scripts relating to this process have the tag `cDNA` and is detailed [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/wiki/SuRE-SNP-pipeline:-cDNA). The steps in this part are as follows:

1. Trimming adapter sequences
2. Counting barcodes
3. (Optional) Barcode complexity curve

The second part of the process is a bit more complex and has the tag `iPCR` and is detailed [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/wiki/SuRE-SNP-pipeline:-iPCR). This stage involves:

1. de-multiplexing the SuRE data based on donor
2. performing rudimentary QC and alignment to a reference genome
3. de-duplicating and merging reads that stem from the same SuRE plasmid based on the barcode
4. integrating with the cDNA data
5. performing peak-calling  
6. performing genotyping of the iPCR fragments

There are also some standalone tools that may be use full outside the scope of SuRE-SNP, those are detailed [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/wiki/SuRE-SNP-pipeline:-standalone-tools). 

1. Enrichment of genomic regions
2. Generation of a fine-mapping table that accepts dynamic input

# Setup

Simply clone the repo `git clone https://github.com/OlivierBakker/CeD-SuRE-SNP.git` or download it. To run the main steps you will only need the scripts in the `pipeline` folder. I realize it is a bit clunky to have this mixed repo, but it is what it is. To cleanup you can simply remove the analysis and pipeline_pilot folders if you are not planning on submitting a pull request. Alternatively you can also fork this repo into your own github, and cleanup from there. I recommend this so you have a record of any changes you may need to make to get it to work in your compute environment.  

To use the pipeline you will need to install several software packages. See the sections 'Pipeline dependencies' below for details. 


### Pipeline dependencies
The pipeline is not built using any pipeline software or container engine such as nextflow / singularity / docker. It was written on UMCG research cluster where the [modules](https://modules.readthedocs.io/en/latest/) system is available. However, you may run into issues if: 

1. this system is not available in your environment or 
2. the module I used is not available.

To fix this you can just remove or comment out the `ml <module name>` lines from the bash scripts, 
and add the software to your `PATH` manually, or build a [conda](https://docs.conda.io/en/latest/) environment with the required software and load that in the script. Apologies for the lack of portability. I have put a (hopefully) complete list of the software dependencies and their versions below. Hopefully newer versions of the software should also work.

Note: In scripts using `cutadapt` I manually set a variable `CUTADAPT` in the script, you will need to override this. This is very ugly, I'll try to fix this asap. Check [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/issues/6) for updates on this. 

Java libraries are detailed in the [build.gradle](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/iPCR-tools/build.gradle) file of the iPCR-tools project. This can be imported manually in gradle or in most modern IDE's. If you are just running the pipeline you don't need to worry about it. A pre-built jar with dependencies can be found [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/iPCR-tools/build/libs/IPCRTools-1.0-SNAPSHOT-all.jar)

#### Dependencies
| Software | Version |
| :--------| :-------|
| Java | 11+ (8 might work too) |
| Cutadapt | 3.5+ |
| Python | 3.6.3 |
| pigz | 2.3 |
| BWA | 0.7.17 |
| Picard | 2.20.5 |
| bash | 4.2.46 |
| macs2 | 2.2.7.1 |
| Anaconda3/conda | 5.3.0 |
| GATK | 3.8.0 |
| VCFtools | 0.1.16 |
| BCFtools | 1.11 |
| SAMtools | 1.9 |
| BEDTools | 2.28.0 |
| HTSlib (bgzip, tabix)| 1.11 |
| R | 3.6+? |

#### R dependencies
| Library | Version |
| :--------| :-------|
| data.table | 1.13.6 |
| MASS | 7.3-53 |
| parallel | NA |

___




