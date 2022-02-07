### 1.1 Trimming adapter sequences

The first step after you get the RNA-seq of the barcode expression back is to select the barcode sequences themselves.
The RNA-seq reads should have a structure as follows. 5'<barcode 20nt> <adapter sequence> <random stuff> 3'. In principle you can just select the first 20nt from the 5' end of the reads to extract the barcodes. However, to make sure that the reads orginate from the SuRE plasmid, we opted to trim on the adapter sequence instead. 

This is achieved by running [cdna-fastq_to_info.sh](pipeline/1_cDNA/1_make_bacode_counts/cDNA-fastq_to_info.sh). This script runs [cutadapt](https://cutadapt.readthedocs.io/en/stable/) to trim the SuRE adapter sequence. Make sure you use cutadapt version 3.5 or greater, as older versions do not support multi threading and writing to an .info file. Change the option `-g` in [cdna-fastq_to_info.sh](pipeline/1_cDNA/1_make_bacode_counts/cDNA-fastq_to_info.sh) to your custom adapter sequence. 

The first argument for this script is the path to the fastq file containing the barcode expression reads. The second argument specifies the output folder. The output is automatically subdivded into folders based on the name of the file. If you are merging data from multiple seqeuncing runs, its easiest to put the output in a single folder. *Just be carefull that you don't input files with the same name, as then it will overwrite the previous results!*

Note: I used a locally installed version of cutadapt defined in the `CUTADAPT` variable. You will need to change this. 

### 1.2 Counting barcodes

The second step is simply counting how many times each barcode occurs in the data. This is done in [cDNA-make_barcode_counts.sh](1_cDNA/1_make_bacode_counts/cDNA-make_barcode_counts.sh). The script takes two arguments. 1. The path to the folder containing the info.gz files generated in step 1.1 and 2: the output folder. For sanity sake I would put the output folder to `output/<sample_name>`
