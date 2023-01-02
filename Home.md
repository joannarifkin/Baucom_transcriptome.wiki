Welcome to the Baucom_transcriptome wiki! 

You can find resources here to perform transcriptome analyses in the [Baucom Lab at the University of Michigan](https://baucomlab.wordpress.com/). 


## Conceptual questions

You're here because you're working on a transcriptome analysis project. 

Great! 

Next, identify your goals. 

Do you want to ...

* quantify expression levels?
   * if so ...
* call SNPs?
* identify GO groups / gene functions?
* categorize mutations into synonymous vs. nonsynonymous? 
* perform tests of selection? (e.g. dn/ds)

## A graphical overview of next-generation sequence analysis

![image](https://user-images.githubusercontent.com/22986506/202009097-07768e34-8b92-47f0-896d-e3566df97506.png)

Typically, in reference-based bioinformatics pipelines, raw sequence data files (.fasta, .fastq, .ubam) are aligned to a reference genome. 

The resulting alignment files (.sam, .bam) are then used to identify read counts or variants (.vcf). 

Genome information such as an index (for efficient searching) or an annotation (.gtf, .gff; identifies regions containing genes or TEs) may be included in some of the analysis steps. 


## Analysis steps

The pages linked below describe parts of transcriptome analysis and link to sample scripts and further resources.

[Getting Started](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Getting-Started) - links to learning to navigate a command line interface and to access computing resources at the University of Michigan

[Using Modules](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Using-modules) - a brief description of the system used on Great Lakes for loading programs and tools

[Downloading and obtaining sequence data](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Downloading-and-obtaining-sequence-data) - a brief guide to retrieving publicly available sequence data from the Sequence Read Archive and Comparative Genomics resources

[Quality control](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Quality-control) - assess the quality of your next-generation sequencing reads


#3. Trim reads (after 1 and 2)
    Deciding whether to trim: trimming off adapters is an extra computational step that adds time. It's probably better for some downstream analyses, but reads clipped by trimming software can often be rescued and some downstream software (e.g. Subreads, GATK, STAR) handles untrimmed reads fine, particularly with RNASeq. Trimming reduces available information, as well as increasing computational demands. Trim if you want to prioritize quality for some applications (e.g. assembly), or skip trimming if you're in a hurry, really want to squeeze every drop out of the sequence data, or are using a pipeline that doesn't require it. Best practices and research findings on this seem to change frequently, so it's a good place to weigh the options and make a judgment call. 
	There are many options; here are example scripts for two of them
    Trimmomatic - powerful, tuneable trimming software for adapter removal and quality trimming
	Trim galore - easy to use wrapper for FastQC and Cutadapt, which automatically removes Illumina adapters
	Detailed instructions: 
		Trimming.txt
    Sample script: 
		Trim_Galore_array.sh
		Trimmomatic_array.sh


#4. Prepare your resources: find your genome, find your annotation (if using), choose your aligner, update your alignment software, and index your genome (before or after 1)
    Remember, a DNA aligner isn't an RNA aligner!
    For short reads: STAR or RSubreads https://academic.oup.com/nar/article/47/8/e47/5345150 | https://doi.org/10.1093/nar/gkz114
    For long reads: GMAP (unlikely to come up) https://academic.oup.com/bioinformatics/article/34/5/748/4562330
	Detailed instructions: 
		Downloading_and_obtaining_sequence.txt
		Index_genome.txt
    Sample scripts: 
		STAR_index.sh
		RSubread_index_script.R
		SLURM_RSubread_index.sh
		RSubread_index_script_interactive.R
		
		
#5. Align your reads!
	
	STAR 2-pass (https://github.com/alexdobin/STAR) is recommended in the Broad Institute's GATK best practices. It is fast and sensitive. The 2-pass structure is tricky, but improves detection of splice junctions. The scripts here draw on this pipeline: https://evodify.com/rna-seq-star-snakemake/

	RSubread is a fast and powerful aligning and read-counting pipeline embedded in R. It can be run either interactively or https://www.biostars.org/p/334107/

	Detailed instructions: 
		Alignment.txt
    Sample scripts: 
		Star_pass_1_array.sh
		Star_pass_2_array.sh
		RSubread_align_interactive.R #Align small numbers of files interactively in RStudio or R running on Great Lakes
		SLURM_RSubread_align.sh #Wrapper for submitting RSubread_align_script.R as a job
		RSubread_align_script.R #Align large numbers of files unattended

#6. Analyze! Select relevant steps below. Note that you can also combine aligning and read-counting steps in RSubread or STAR, but the more steps you do at once, the more issues you have to debug when it doesn't work.

#7. Post-process BAM files
	
	Some post-processing of alignment files is often advisable. E.g., sorting, adding or changing read groups, and marking PCR duplicates. Which steps are relevant will depend on your downstream goals. 
		
		Sorting is almost always a good idea because it makes downstream steps more efficient. It can be incorporated into mapping (Star_pass_2_array.sh outputs sorted reads) or done separately.
		
		The GATK best practices workflows include more BAM processing, but are less useful for non-model systems. Read groups are required in GATK tools. 
		
		Marking PCR duplicates can be useful for SNP-calling. However, it shouldn't be used with RADseq or read-counting. 

		Sample scripts: 
		

#7. Quantify expression levels

	#To count reads, read-counting software looks at the .bam or .sam alignment files, identifies the depth at different sites, and compares the depth across samples. Generally, the counting and comparison processes are tightly integrated. 

    Count reads - RSubread-featureCounts, featureCounts, cuffdiff2
		#All these read-counters will take in alignment files (.bam or .sam) and output a table of read depths. Note that featureCounts is an independent program implemented in the RSubread package and able to run independently. 

    Compare read counts - edgeR, deSEQ2 
	
	Visualize data using VIDGER
    
#8. Call SNPs

	#Filter SNPs


    Relevant papers:  
        https://doi.org/10.1186/s13059-016-0881-8
