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

___


## cDNA Step 1: Extracting and counting barcode expression

### 1.1 Trimming adapter sequences

The first step after you get the RNA-seq of the barcode expression back is to select the barcode sequences themselves.
The RNA-seq reads should have a structure as follows. `5'<barcode 20nt> <adapter sequence> <random stuff> 3'`. In principle you can just select the first 20nt from the 5' end of the reads to extract the barcodes. However, to make sure that the reads orginate from the SuRE plasmid, we opted to trim on the adapter sequence instead. 

This is achieved by running [cdna-fastq_to_info.sh](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/1_cDNA/1_make_bacode_counts/cDNA-fastq_to_info.sh). This script runs [cutadapt](https://cutadapt.readthedocs.io/en/stable/) to trim the SuRE adapter sequence. Make sure you use cutadapt version 3.5 or greater, as older versions do not support multi threading and writing to an .info file. Change the option `-g` in [cdna-fastq_to_info.sh](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/1_cDNA/1_make_bacode_counts/cDNA-fastq_to_info.sh) to your custom adapter sequence. 

The first argument for this script is the path to the fastq file containing the barcode expression reads. The second argument specifies the output folder. The output is automatically subdivided into folders based on the name of the file. If you are merging data from multiple sequencing runs, its easiest to put the output in a single folder. *Just be carefull that you don't input files with the same name, as then it will overwrite the previous results!*


Note: I used a locally installed version of cutadapt defined in the `CUTADAPT` variable. You will need to change this. 

#### Input

| Argument | description |
| :--- | :-----------|
| #1 | The fastq file (may be zipped) containing the barcode expression
| #2 | The output folder. The basename of #1 is appended


#### Output

| File | description |
| :--- | :-----------|
| `<prefix>.info.gz` | The cutadapt info file to feed into the next step
| `<prefix>.fq.gz` | The 3' end of the cut seqeunces

---

### 1.2 Counting barcodes

The second step is simply counting how many times each barcode occurs in the data. This is done in [cDNA-make_barcode_counts.sh](https://github.com/OlivierBakker/CeD-SuRE-SNP/blob/master/pipeline/1_cDNA/1_make_bacode_counts/cDNA-make_barcode_counts.sh). The script takes two arguments. 1. The path to the folder containing the info.gz files generated in step 1.1 and 2: the output folder. For sanity sake I would put the output folder to `output/<sample_name>`

The actual counting is done using IPCRTools -T MakeBarcodeCounts. The advantage to this is that I have found it to be quite a lot speedier than `sort <barcodes> | uniq -c`. Another advantage is that it outputs a barcode histogram

#### Input

| Argument | description |
| :--- | :-----------|
| #1 | Path to a folder containing all the .info.gz files for a sample
| #2 | The output folder. Recommend using `output/<sample_name>`


#### Output 

| File | description |
| :--- | :-----------|
| `<prefix>.barcode.counts.gz` | The counts of the unique barcodes
| `<prefix>.barcodes.gz` | The file containing all barcodes, including duplicates
| `<prefix>.count.histogram.tsv.gz` | The histogram of barcode counts. Can be loaded in R for plotting
| `<prefix>.discarded.barcodes.txt.gz` | The rejected barcodes that did not match the adapter sequence

---

### 1.3 (Optional) Barcode complexity curve

To gauge the sequencing complexity IPCRTools contains an option which randomly down-samples the barcodes. It takes as input the `<sample>.barcodes.gz` file from **step 1.2**. Use the argument `--simple-reader` to slightly speed up this analysis. This analysis is a bit memory hungry (~50GB) as it keeps all the barcodes in RAM. This is the quickest way to select random subsets from the data which avoids extensive IO operations. If there is a need its probably possible to do a random read directly on the `<sample>.barcodes.gz` files. 

It outputs a .tsv file where the first line represents the number of barcodes. The line below represents the the number of those barcodes that is unique. These two can be plotted against each other directly or represented as 1-(percentage unique) to show the complexity curve.

 #### Input

| Argument | description |
| :--- | :-----------|
| -T MakeBarcodeComplexityCurve | The tool type
| -b `<path>` | The path to the input `.barcodes.gz` file |
| --simple-reader | Should the simple reader be used to read barcodes. Has a small speedup, but file may only contain barcodes |
| -o `<path>`| The output prefix. Recommend using `output/<sample_name>`


#### Output 

| File | description |
| :--- | :-----------|
| `<prefix>.uniqueBarcodeCounts` | The file that contains the down sampled set size and the number of unique barcodes in that set



