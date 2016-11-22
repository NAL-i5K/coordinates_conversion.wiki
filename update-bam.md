## Requirement:
* Install Python 2.7
* Install Python [pysam] (http://pysam.readthedocs.io/en/latest/api.html) module  
`sudo pip pysam`

## Testing enviroment:
* Python 2.7
* Python pysam module (0.9.1.4) installation
* [samtools](http://samtools.sourceforge.net/) (1.3.1)
* htslib (1.3.1)

## Input preparation:
* match.tsv: the output from fasta_diff.py [wiki](https://github.com/NAL-i5K/coordinates_conversion/wiki/fasta_diff.py)
* Bam file: the Bam file you want to update  

*Before start process BAM file, you should sort and build index first!*  
###sorting BAM file  
    samtools sort input.bam input_sorted.bam
###build index  
    samtools index input_sorted.bam


## Quick Start
Use the output match.tsv from fasta_diff.py to convert coordinates and IDs in BAM file  

     python bam_update.py -a match.tsv input_sorted.bam  

## Example output INFO


## Output files:
    1. [user file name]_updated.bam
    2. [user file name]_removed.bam

## Introduction
In version 1.1, we will convert all the coordinates, IDs and some SAM attributes in BAM file.
  
The coordinates and IDs are converted by the following algorithm
*new sequence are 100% matches with old sequence
    - Information in match.tsv
    
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold748 | 0 | 129757 | KK245913.1 | 0 | 129757

    - alignment in BAM file has next read information
original BAM file:  

1. new sequence is a 100% matches substring of the old sequence  

* Information in match.tsv  
  
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold4139 | 2368 | 8532 | JHOM01041610.1 | 0 | 6164

* original bam file  
  
    CCRI0219:155:C2LNBACXX:1:2210:11347:56234       137     Scaffold4139    3375    50      49M     *       0       0       GGTGATCGGCCACACTGGGACTGAGACACGGCCCAGACTCCTACGGGAG       IJ2CFHGIIIJJDIIIIIIDHIIEIJIGIIJGGIHHE?;BEECCBCD;@       MD:Z:1A5A41     RG:Z:RG1        XG:i:0  NH:i:1  NM:i:2  XM:i:2  XN:i:0  XO:i:0  AS:i:-12        YT:Z:UU
    CCRI0219:155:C2LNBACXX:2:2309:8226:67769        83      Scaffold4139    3387    50      87M     =       3341    -133    CACTGGGACTGAGACACGGCCCAGACTCCTACGGGAGGCAGCAGTGGGGAATATTGGACAATGGGCGAAAGCCTGATCCAGCAATGC CA@CDDDDDEDDDDB<DDBDDDCACDDDDBADDDEDEDEFECFFHHGHJJIHEIHIHEJJJIJIIGJIJJIGIIIIIJJJIIJJJIJ MD:Z:67C14C4    RG:Z:RG1        XG:i:0  NH:i:1  NM:i:2  XM:i:2  XN:i:0  XO:i:0  AS:i:-12        YT:Z:UU
    
    





old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold1688 | 0 | 390 | KK246853.1 | 0 | 390
Scaffold1688 | 2775 | 4110 | KK246853.1 | 2775 | 4110
Scaffold1688 | 4670 | 5814 | KK246853.1 | 4670 | 5814
Scaffold1688 | 8337 | 8871 | KK246853.1 | 8337 | 8871
Scaffold1688 | 10333 | 11477 | KK246853.1 | 10333 | 11477

