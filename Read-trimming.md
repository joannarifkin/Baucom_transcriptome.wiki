 Deciding whether to trim: trimming off adapters is an extra computational step that adds time. It's probably better for some downstream analyses, but reads clipped by trimming software can often be rescued and some downstream software (e.g. Subreads, GATK, STAR) handles untrimmed reads fine, particularly with RNASeq. Trimming reduces available information, as well as increasing computational demands. Trim if you want to prioritize quality for some applications (e.g. assembly), or skip trimming if you're in a hurry, really want to squeeze every drop out of the sequence data, or are using a pipeline that doesn't require it. Best practices and research findings on this seem to change frequently, so it's a good place to weigh the options and make a judgment call. 
	There are many options; here are example scripts for two of them
    Trimmomatic - powerful, tuneable trimming software for adapter removal and quality trimming
	Trim galore - easy to use wrapper for FastQC and Cutadapt, which automatically removes Illumina adapters
	Detailed instructions: 
		Trimming.txt
    Sample script: 
		Trim_Galore_array.sh
		Trimmomatic_array.sh