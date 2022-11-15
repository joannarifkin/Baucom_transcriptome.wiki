# Questions before you start

Where will you store your sequence? Is this short-term or long-term storage? Most likely, you'll want to store the raw sequence in /turbo for future lab use. Create a directory (folder) in /turbo/rsbaucom (long-term storage), /scratch/rsbaucom_root/rsbaucom0 (short-term high-volume storage), or your home directory.

`mkdir your_new_directory`

## Downloading sequence you generated

Most sequencing facilities will give you a portal or wget script to download new reads. Follow the instructions that came with your sequence.

## Using the SRA toolkit to download publicly available sequence

The Sequencing Read Archive (SRA) is a repository of publicly available data generated from publicly funded research. You can find a wide range of sequence there, and may be able to use it to expand your own analyses (e.g. by comparing _Ipomoea purpurea_ to _Ipomoea batatas_). 

First, activate the SRA tools module in the Baucom lab directory:
	
`module use /nfs/turbo/rsbaucom/lab/Lmod`

`module load SRA_tools_module`

Or, install your own copy of SRA toolkit in your the directory of your choice from the SRA tools repository (https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit).
	
Then, identify the SRA project and samples you want to download. As an example, let's use some samples from Megan Van Etten's work (https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA515629). Use the "Send to" button to download a csv describing what the files are - Send to > File > RunInfo

![The send to menu](https://user-images.githubusercontent.com/22986506/201995645-b8ab2e6a-ab29-40a2-88c2-058f749f3c2b.png)

	
Downloading a single file:

`vdb-config --prefetch-to-cwd` #Set the download destination directory to the working directory ("cwd" = "current working directory")

`prefetch SRR13449534` #This command prepares the download

`fasterq-dump SRR13449534` #Download the file (fasterq-dump is the high speed version of fastq-dump, which "dumps" a fastq file onto the local server)

`gzip SRR13449534.fastq &` #Compress the fastq file so it takes up less space
	
For multiple files, use a slurm script like this example (https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Download_from_SRA_array.sh). This is a slurm script to download SRA files from an id list like this one (https://github.com/joannarifkin/Baucom_transcriptome/blob/main/id_list.txt). 

To modify it for your own needs, you must 1) enter the file location you wish to download into, 2) make your own id list, and 3) change the line #SBATCH --array=1-89%10. The current format runs an array of 89 jobs, maximum 10 at a time. The first number should be the length of your list, and the one after the "%" should be the number of downloads you want happening simultaneously. 

There are a variety of other approaches to batch downloading from the SRA. Explore what works for you. You can find details and examples here (https://github.com/ncbi/sra-tools/wiki/08.-prefetch-and-fasterq-dump)

## Downloading a genome or annotation from COGE

COGE, the Comparative Genomics platform, contains genomes and annotations (files that describe the genomic location of "features," such as genes or TEs) for many species. Use a web browser to navigate to the genome of your choice - e.g., the Ipomoea purpurea genome (https://genomevolution.org/coge/GenomeInfo.pl?gid=58735).

![Downloading a genome from COGE](https://user-images.githubusercontent.com/22986506/201996058-ec03da02-b26d-4cb3-952f-f8d62f498249.png)


You can interact with COGE either through the graphical interface (click the file format you want, then transfer it using FileZilla) or the command line (right click the file format you want, copy the address, and run the command below in the folder you want to put your genome in).

`wget https://genomevolution.org/coge/api/v1/genomes/58735/sequence` #Download the Ipomoea purpurea genome fasta sequence from the command line.

COGE may add a string to the beginning of genome fasta headings. Eric Lyons believes this was done "to make blastdb happy when dealing with string vs number names for chromosomes" and provides a perl script to fix it:

`cp Ipomoea_purpurea.faa Ipomoea_purpurea_headings_fixed.faa`

`perl -i -p -e "s/^lcl\|//g" Ipomoea_purpurea_headings_fixed.faa &`

STAR requires a gtf. If only a gff was available, you can convert it with converting with gffread (https://github.com/gpertea/gffread)
		
`module use /nfs/turbo/rsbaucom/lab/Lmod`

`module load gffread_module`

`gffread -T Ipomoea_purpurea_annos1-cds0-id_typename-nu1-upa1-add_chr0.gid58735.gff -o Ipomoea_purpurea_annos1-cds0-id_typename-nu1-upa1-add_chr0.gid58735.gtf &`

