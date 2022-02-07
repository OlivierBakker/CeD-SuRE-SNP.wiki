Welcome to the CeD-SuRE-SNP wiki! Here I will outline the steps we applied to convert multiplexed SuRE data to an analyzable format.


### Notes on software dependencies
The pipeline is not built using any pipeline software or container engine such as nextflow / singularity / docker. It was written on UMCG research cluster where the [modules](https://modules.readthedocs.io/en/latest/) system is available. However, you may run into issues if 1. this system is not available in your enviroment or 2. the module I used is not available. To fix this you can just remove or comment out the `ml <module name>` lines from the bash scripts, and add the software to your `PATH` manually, or build a [conda](https://docs.conda.io/en/latest/) environment with the required software and load that in the script. Apologies for the lack of portability. I have put a (hopefully) complete list of the software dependencies and their versions below. Hopefully newer versions of the software should also work.

Note: In scripts using `cutadapt` I manually set a variable `CUTADAPT` in the script, you will need to override this. This is very ugly, I'll try to fix this asap. Check [here](https://github.com/OlivierBakker/CeD-SuRE-SNP/issues/6) for updates on this. 

Java libraries are detailed in the [build.gradle](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/iPCR-tools/build.gradle) file of the iPCR-tools project. This can be imported manually in gradle or in most modern IDE's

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
