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
* explore population genetics (e.g. Fst, pi)?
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

[Trimming reads](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Read-trimming) - remove or truncate reads that fail quality cutoffs

[Prepare genome resources](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Genome-resources-for-RNAseq) - guide to identifying and indexing a genome, adding an annotation, and selecting an aligner

[Align reads](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Align-reads) - match sequencing reads to locations in the genome to identify variants and count read depths		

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
