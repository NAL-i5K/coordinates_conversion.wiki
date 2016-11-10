# Requirement:
    * Install Python 2.7
    * Install Python pysam module
        sudo pip pysam

# Testing enviroment:
    1. Python 2.7
    2. Python pysam module (0.9.1.4) installation
    3. samtools (1.3.1)
    4. htslib (1.3.1)

# Input preparation:
    1. match.tsv: the output from fasta_diff.py
    2. Bam file

# Outputs:
    1. [user file name]_updated.bam
    2. [user file name]_removed.bam

# Quick start:
    1. Index BAM file
        samtools index input.bam
    2. Use the output match.tsv from fasta_diff.py to convert coordinates and IDs in BAM file
        python bam_update.py -a match.tsv input.bam

