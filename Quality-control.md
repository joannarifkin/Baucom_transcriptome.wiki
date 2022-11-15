It's a good idea to examine the quality and depth of sequencing reads before performing any analyses.

In this section, you can find instructions to

* 	Use FastQC to get a file-by-file picture of what's up with your reads
* 	Use MultiQC to summarize FastQC results for many files

Note that different sequencing types bring different QC expectations for your sequencing type. Take a moment to think about the expectations about levels of sequence duplication, read length, and quality depending on whether you are using short- or long-read sequencing of a whole-genome library, a transcriptome library, a reduced representation library, etc.

For example, transcriptome sequencing and RADseq will both have higher levels of sequencing duplication than a genome-skimming library preparation.
		
## Running FastQC

FastQC(https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a reliable and accessible quality-control package for sequencing reads.

To use it on Great Lakes, first locate and load the module:

`module spider fastqc`

`module load Bioinformatics`

`module load Bioinformatics  gcc/10.3.0-k2osx5y`

`module load fastqc/0.11.9-p6ckgle`


To run FastQC on all the files in the directory, modify the script FastQC_array.sh(https://github.com/joannarifkin/Baucom_transcriptome/blob/main/FastQC_array.sh) according to your needs. Replace the file path in the line 


`"file=$(ls ./*.fastq.gz | sed -n ${SLURM_ARRAY_TASK_ID}p)"`


(specifically the "./*.fastq.gz") to point to the directory containing your reads. 


Run it from the directory where you'd like the analysis to be. It will create a new directory to store the output.


## Summarize FastQC results with MultiQC

Rather than looking at each FastQC result individually, summarize them with MultiQC

At present, the easiest way is to just install your own copy: https://multiqc.info/docs/#installing-multiqc

Use the following commands: 

`python3 -m pip install --user multiQC`

`python3 -m pip install --user numpy --upgrade`

`python3 -m pip install --user matplotlib --upgrade`

Then, to run MultiQC on all the files in a directory of sequence, run the following commands:
 
`multiqc . &` #Run on current directory

OR

`multiqc /results/` #Run on directory via path

#MultiQC will generate an .html file. The easiest way to see this is to open the Great Lakes GUI (see "Great Lakes Remote Desktop"(https://arc.umich.edu/greatlakes/user-guide/#document-5) or transfer it to your computer.

#Output
  /// MultiQC 🔍 | v1.12

|           multiqc | Search path : /gpfs/accounts/rsbaucom_root/rsbaucom0/jlrifkin/Transcriptome_fitness_expression/FastQC
|         searching | ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 178/178

[jlrifkin@gl-login2 FastQC]$ |            fastqc | Found 89 reports
|           multiqc | Compressing plot data
|           multiqc | Report      : multiqc_report.html
|           multiqc | Data        : multiqc_data
|           multiqc | MultiQC complete

[1]+  Done                    multiqc .

In transcriptome sequence, we expect to see high levels of sequence duplication. 


## Special cases

If for some reason you need to install your own version:

> Download FastQC from this website: https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc

> Transfer the zip file into your software directory on Great Lakes and unzip it ("unzip fastqc[version].zip")

> INSTALL.txt contains instructions to run FastQC

> Add FastQC to your path, either permanently via your .bash_profile or using this command: export PATH=$PATH:/path/to/FastQC


You can also run FastQC interactively if you just want to look at one file at a time. To do this, you will either have to enable X11 forwarding (beyond the scope of this guide, but easily searchable) or run it on Great Lakes in GUI mode (see "Great Lakes Remote Desktop"(https://arc.umich.edu/greatlakes/user-guide/#document-5))

For a single file, interactively:

`zcat your_file.fastq.gz | fastqc stdin -o FastQC &`