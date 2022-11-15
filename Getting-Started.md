# General resources

Many bioinformatics analyses are performed in high-performance computing (HPC) environments. There is a learning curve to this, and it is beyond the scope of this guide. To use the tools in this repository, you will need to familiarize yourself with navigating a Linux shell. 

Here are three places you can learn:

Software Carpentry's introductory tutorial (https://swcarpentry.github.io/shell-novice/)

Practical Computing for Biologists (https://practicalcomputing.org/)

Training and workshops at the University of Michigan (https://arc.umich.edu/events/)



# Setting up your Great Lakes account

You will need an account on Great Lakes, the UMich high-performance computing (HPC) resource. You can find it [Great Lakes user guide](https://arc.umich.edu/greatlakes/user-guide/). 

1. Fill out the form [Login request] (https://arc-ts.umich.edu/login-request/) to request your own Great Lakes login.
2. Have Gina use the portal [Great Lakes portal] (https://portal.arc.umich.edu/projects) to add you to the rsbaucom0 slurm account. This will allow you to use the slurm queuing system and the /scratch storage allocation. /scratch is for short-term storage of large files (e.g. intermediate .bam files). Learn more here (https://arc.umich.edu/scratch-storage/).
3. Have Gina add you to the rsbaucom-lab group on /turbo. /turbo is for shared long-term storage. Learn more here (https://arc.umich.edu/document/what-is-turbo/). 

When your accounts are set up, follow the Great Lakes user guide [Great Lakes user guide](https://arc.umich.edu/greatlakes/user-guide/) to access web-based open on demand resources (RStudio, Matlab, Jupyter) and the command-line interface. 

# Running scripts on Great Lakes

Many of the examples here are shell scripts - files with the format name.sh. These issue a series of commands to the computer non-interactively. 

To run them yourself, you will need to make your own copies and modify them for your needs, then change the permissions so you can run them.

## Making your own copies

There are many ways to do this! You can download scripts from this repository to your own computer and edit them, download them directly to Great Lakes and edit them, or even fork this repository and edit it.

To download a script from the repository directly to your computer:

> Click "raw" at the top right of the file. Right click on the screen and click "Save as" to save the file. 

To edit an existing script on your computer:

> Use a development text editor like Notepad++ or VSCode. This will save you headaches. 

To download a script from the repository directly to Great Lakes:

`wget https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Download_from_SRA_array.sh`

To edit an existing script in Great Lakes:

`vi Download_from_SRA_array.sh` #Press "i" to edit. Use ":w" to save and ":q" to exit

## Changing permissions 

`chmod u+x scriptname.sh` #This makes a script "executable" so you can run it as a program

## Running the script

`./script.sh` #will run a basic bash script as a program. Only do this for small, non-slurm scripts. 

`sbatch scriptname.sh` #will submit a slurm script as a batch job.

Either of these commands will create a job number that you can use to track your progress.

## Seeing running jobs

`squeue -u [yourusername]` #will show your running jobs

`my_job_statistics [jobid]` #will output statistics on a completed job