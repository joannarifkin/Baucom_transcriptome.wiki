Genomes must be prepared for alignment. 

## Finding a genome

If you don't already have the reference genome for your study organism, you may need to [download it](). Model systems tend to have species-specific resources (e.g. [TAIR](https://www.arabidopsis.org/), [Wormbase](https://wormbase.org//), [MimuBase](http://mimubase.org/)). Many non-model genomes can be found at [CoGe](https://genomevolution.org/coge/).

Here is a guide to [Downloading and obtaining sequence](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Downloading_and_obtaining_sequence.txt)

## Genome annotation

An annotation file (e.g. a gtf or gff) identifies genomic features (e.g. genes or TEs). Annotations are necessary for many transcriptome analyses, such quantifying differential expression. However, they are not necessary for calling SNPs.

## Selecting an aligner and indexing a genome

Alignment software is designed to search efficiently for the best mapping position for each read. It does this by creating an index of kmers in the genome. 

RNA aligners must be "splice-aware" - i.e., they compensate for gaps in alignment resulting from introns. 

For short reads: STAR or RSubreads https://academic.oup.com/nar/article/47/8/e47/5345150 | https://doi.org/10.1093/nar/gkz114

For long reads: GMAP (unlikely to come up) https://academic.oup.com/bioinformatics/article/34/5/748/4562330

### Instructions and sample scripts

(Instructions for indexing genomes with STAR and RSubreads)[https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Index_genome.txt]

[Sample SLURM STAR index script](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/STAR_index.sh) - this can also be run interactively! It includes an optional genome annotation, which lets STAR include gene locations in its index.

[Sample interactive RSubread script for running in R](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/RSubread_index_script.R) - run this interactively or via the SLURM wrapper below. 	

[Sample SLURM wrapper to submit an RSubread indexing job](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/SLURM_RSubread_index.sh) - if for some reason you want to submit your genome indexing job via SLURM rather than running it interactively. 
