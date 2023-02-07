Sequence aligners identify the location of next-gen sequencing reads. Aligning reads is a key step in identifying important variation in RNA sequencing experiments.

This guide includes two programs you can use for alignment: STAR 2-pass and RSubread. Decide which to use based on your goals


### Aligning with STAR 2-pass

[STAR 2-pass](https://github.com/alexdobin/STAR) has long been the recommended RNA-seq aligner from the [Broad Institute's GATK best practices](https://gatk.broadinstitute.org/hc/en-us/articles/360035531192-RNAseq-short-variant-discovery-SNPs-Indels-). STAR 2-pass first aligns all samples to collect a database of splice junctions, then repeats the alignment with the complete list of splice junctions as priors.
	
First, make sure your genome is indexed (see [preparing genome resources](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Genome-resources-for-RNAseq)).

Read the STAR manual to learn what the different options mean, and adjust them for your needs.

The first script, [Star_pass_1_array.sh](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Star_pass_1_array.sh) collects a list of .fastq.gz files (the expression as written calls 5 files) into an array and runs them as parallel jobs. You can adjust the timing and sequencing of jobs, as well as the number of cores and amount of RAM, based on your needs. 

To speed up run time, increase the values in "#SBATCH --cpus-per-task=6" and "#SBATCH --mem=6GB." Note that the number in "--runThreadN" should match and cannot exceed the number in --cpus-per-task. 
	
You have three options for version. Adding 

				module load Bioinformatics
				module load Bioinformatics  gcc/10.3.0-k2osx5y
				module load star/2.7.6a-aekjdpr
				
will call the STAR version installed on Great Lakes for general use. 
		
Alternatively,
		
				module use /nfs/turbo/rsbaucom/lab/Lmod
				module load STAR_module
		
will call version 2.7.10a, installed in the Baucom lab turbo storage for lab use.
		
Or you can install a newer version and add it to your path.
		
To run the first pass, use an adaptation of Star_pass_1_array.sh. Submit the script with "sbatch Star_pass_1_array.sh" (or similar). Pay attention to memory and time limits - alignment is a memory-intensive process. If you're getting out-of-memory errors, increase the --mem-per-CPU allocation. Use "my_job_statistics <job_ID>" when you're done to right-size the memory allocation.
		
[Collect_splice_jxns.sh](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Collect_splice_jxns.sh) will filter and collect the splice junctions from Pass 1. It is a simple bash script rather than a slurm script, because it is small and resource-light enough that queueing it isn't necessary. You could adapt it into a slurm script if you wanted to. To run it, make it executable ("chmod u+x Collect_splice_jxns.sh") and run "bash Collect_splice_jxns.sh" on your own executable version with the correct file locations. 
	
Splice junctions do not need to be concatenated - it's just easier to concatenate them first. But you can also supply all the individual splice junction files. Splice junction filtering is optional. 
	
[Star_pass_2_array.sh](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Star_pass_2_array.sh) is similar to pass 1 except ... it's pass 2. It includes a link to the splice junctions generated in pass 1 and outputs sorted rather than unsorted .bam files. 
	
	
### Aligning with RSubread


[RSubread](https://bioconductor.org/packages/release/bioc/html/Rsubread.html) is a fast and powerful aligning and read-counting pipeline embedded in R. It can be run interactively through R or wrapped in a SLURM script. 

[RSubread_align_interactive.R](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/RSubread_index_interactive.R) contains a demonstration script for installing RSubread and running it interactively via R on Great Lakes.  #Align small numbers of files interactively in RStudio or R running on Great Lakes. To use R on Great Lakes, either generate an interactive GUI batch session (https://greatlakes.arc-ts.umich.edu/pun/sys/dashboard/batch_connect/sessions) or use R in the command line (first run "module load R" and then "R"). 

[RSubread_align_script.R](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/RSubread_align_script.R) and [SLURM_RSubread_align.sh](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/SLURM_RSubread_align.sh) can be combined to align large numbers of files unattended. SLURM_RSubread_align.sh is a simple program that runs RSubread_align_script.R, which calls the RSubread library to align your reads. 

