Prepare your resources: find your genome, find your annotation (if using), choose your aligner, update your alignment software, and index your genome (before or after 1)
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