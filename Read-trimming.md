Based on the results of your quality control, you may wish to trim your reads.

In this section, you will find instructions on

*    Deciding whether to trim
*    How to run read-trimming software

## Deciding whether to trim

Trimming off adapters is an extra computational step that adds time. It's better for some downstream analyses, but reads clipped by trimming software can often be rescued and some downstream software (e.g. Subreads, GATK, STAR) handles untrimmed reads fine, particularly with RNASeq. Trimming reduces available information, as well as increasing computational demands. Trim if you want to prioritize quality for some applications (e.g. assembly), or skip trimming if you're in a hurry, really want to squeeze every drop out of the sequence data, or are using a pipeline that doesn't require it. 

Best practices and research findings on this seem to change frequently, so read the methods of a few recent papers related to your application. 

## Read trimming

There are many read-trimming options. Here are example scripts for two of them:

    [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) is a powerful, tuneable trimming software for adapter removal and quality trimming. 

    [TrimGalore](https://github.com/FelixKrueger/TrimGalore) is an easy to use wrapper for FastQC and Cutadapt, which automatically removes Illumina adapters

	[Detailed instructions for running trimming programs on Great Lakes](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Trimming.txt)

	[Sample script for running TrimGalore on many files](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Trim_Galore_array.sh)

	[Sample script for running Trimmomatic on many files](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Trimmomatic_array.sh)
