## Introduction
Convert all the coordinates, IDs and some SAM attributes in a BAM file. Requires output from [fasta_diff.py](https://github.com/NAL-i5K/coordinates_conversion/wiki/fasta_diff.py).
  
The coordinates are converted by the following algorithm    
* BAM_new_start = BAM_old_start - match_old_start + match_new_start  
* BAM_old_end = BAM_old_end - match_old_start + match_new_start  
  
In the following situation, the  alignment will be removed.  
* BAM_old_start and BAM_old_end coordinates not contained within match_old_start to match_old_end   
* Reference sequence name not found in the match.tsv file (output file from [fasta_diff.py](https://github.com/NAL-i5K/coordinates_conversion/wiki/fasta_diff.py)) 
* Reference name of the mate/next read not found in the BAM file  
* Position of the mate/next read outside the range of match_old_start to match_old_end  
  
### The header section  
  
    @HD     VN:1.0  SO:coordinate  
    @SQ     SN:Scaffold1    LN:3368518  
    @SQ     SN:Scaffold10   LN:426552  
    @PG     ID:TopHat       VN:2.1.0        CL:/home/abuechle/bin/tophat-2.1.0.Linux_x86_64/tophat -o /nfs/projects/solexa/analysis/Onthophagus_Zattara/tophatRC/GSF-863-22-ctrlM-BRN_S22_R1_001.fastq.gz_run1_thout --transcriptome-index=/nfs/projects/solexa/analysis/Onthophagus_Zattara/GenomeGuidedOnthophagusAssembly/transcriptome-index -p 8 --b2-very-sensitive --read-edit-dist 2 /nfs/projects/solexa/analysis/Onthophagus_Zattara/GenomeGuidedOnthophagusAssembly/Otaur.scaffolds /nfs/projects/solexa/analysis/Onthophagus_Zattara/fastq_run1/reverse_complement//GSF-863-22-ctrlM-BRN_S22_R1_001.fastq.gz  
  
Tag | Description | state  
 --- | ---  | ---    
VN | Format version. | remain the same
SO | Sorting order of alignments. | remain the same
SN | Reference sequence name. | updated
LN | Reference sequence length. | updated
ID | Format version. | remain the same
PN | Program name. | remain the same

  
### The alignment section  
Col | Field | Type | Brief description | state
--- | --- | --- | --- | --- | 
1 | QNAME | String | Query template NAME | remain the same
2 | FLAG | Int | bitwise FLAG | remain the same
3 | RNAME | String | Reference sequence NAME | updated
4 | POS | Int | 1-based leftmost mapping POSition | updated
5 | MAPQ | Int | MAPping Quality | remain the same
6 | CIGAR | String | CIGAR string | remain the same
7 | RNEXT | String | Ref. name of the mate/next read | updated
8 | PNEXT | Int | Position of the mate/next read | updated
9 | TLEN | Int | observed Template LENgth | remain the same
10 | SEQ | String | segment SEQuence | remain the same
11 | QUAL | String | ASCII of Phred-scaled base QUALity+33 | remain the same
12 | TAGs | String | optional fields on a SAM/BAM Alignment | updated partially

### SAM attributes
####  Standard meaning tag
tag | description | state 
--- | --- | --- 
CC:Z | reference name of the next hit; “=” for the same chromosome(e.g. CC:Z:= ,CC:Z:Scaffold6) | CC:Z:= will become CC:A:= and the reference name of the next hit will be converted to new_id
CP:i | leftmost coordinate of the next hit (e.g. CP:i:129991) | The coordinate will be converted.
**If the next hit is not found in the bam file, this alignment will be removed**  

  
* Due to different programs have different attribute tags, tags will be updated according to the information in the @PG tag.  
* Currently, bam_update.py can only handle the program in the Program_list.  
*If the program id is "tophat" not "TopHat", bam_update.py won't recognize it.*   
`Program_list = ["TopHat","STAR","Bowtie","BWA"]`  
* bam_update.py assumes that the bam header information will have only one program.   
  
####Example  
**CASE1** 
   
    @PG     ID:TopHat       VN:2.1.0  
    @PG     ID:TopHat-32139BF8  
* Program record identifier will be "TopHat"  
  
**CASE2**  
  
    @PG     ID:TopHat-32139BF8  
    @PG     ID:TopHat       VN:2.1.0  
* Program record identifier will be "TopHat"  
  
**CASE3**  
  
    @PG     ID:TopHat       VN:2.1.0  
    @PG     ID:STAR       VN:2.1.0  
* Program record identifier will be "STAR"    
* bam_update.py may print out `Program record identifier TopHat` and `Program record identifier STAR`;However, bam_update.py will only handle the Custom tag of STAR.
  
**If bam_update.py can't recognize the program id, it will only update CC and CP tag.**


####TopHat
tag | description | state 
--- | --- | --- 
XG:i | the number of gap extensions, for both read and reference gaps, in the alignment. | ignore
XM:i | the number of mismatches in the alignment | ignore
XN:i | the number of ambiguous bases in the reference covering this alignment | ignore
XO:i | the number of gap opens, for both read and reference gaps, in the alignment. | ignore
XS:Z | if either fr-firststrand or fr-second strand is specified, every read alignment will have an XS attribute tag as explained below.  (e.g. XS:A:+, XS:A:-) | ignore
####Bowtie
tag | description | state 
--- | --- | --- 
XA:i:<N> | Aligned read belongs to stratum. | ignore
####STAR
tag | description | state 
--- | --- | --- 
jI:B:I,Start1,End1,Start2,End2,… | Start and End of introns for all junctions (1-based) | Need to update! Currently, if this tag is detected in the bam file, the program will just show warning messages.  
####BWA
tag | description | state 
--- | --- | --- 
XA | Alternative hits; format: (chr,pos,CIGAR,NM;)* | Need to update! Currently, If this tag is detected in the bam file, the program will just show warning messages.
X0 | Number of best hits | ignore
X1 | Number of suboptimal hits found by BWA | ignore
XN | Number of ambiguous bases in the referenece | ignore
XM | Number of mismatches in the alignment | ignore
XO | Number of gap opens | ignore
XG | Number of gap extentions | ignore
XT | Type: Unique/Repeat/N/Mate-sw | ignore
XS | Suboptimal alignment score | ignore
XF | Support from forward/reverse alignment | ignore
XE | Number of supporting seeds | ignore

##Quick start
### Requirement:
* [samtools](http://samtools.sourceforge.net/)
* Install Python 2.7
* Install Python [pysam](http://pysam.readthedocs.io/en/latest/api.html) module  
`sudo pip install pysam`

### Testing enviroment:
* Python 2.7
* Python pysam module (0.9.1.4) installation
* samtools (1.3.1)
* htslib (1.3.1)
      
### Input preparation:
* match.tsv: the output from fasta_diff.py [wiki](https://github.com/NAL-i5K/coordinates_conversion/wiki/fasta_diff.py)
* Bam file: the Bam file you want to update  

*Before processing the BAM file, you should sort and build index first!*  
###sorting BAM file (optional) 
    samtools sort input.bam -o input_sorted.bam
###build index  
    samtools index input_sorted.bam


### Usage:
     python bam_update.py -a match.tsv input_sorted.bam  
  
### Example output INFO
    $ python bam_update.py -a match.tsv Aros_ID06.bam
    INFO       Reading alignment data from: match.tsv...   
    INFO       Alignments: 522
    INFO       Processing bam file: Aros_ID06.bam...
    INFO       Update tag SN and LN....
    INFO       Program record identifier TopHat
    INFO       Standard meaning tag: CC:Z, CP:i will be updated...
    INFO       Updated Alignments: 13483587
    INFO       Removed Alignments: 0


### Output files:
    1. [user file name]_updated.bam
    2. [user file name]_removed.bam

###Result examples  
**Header**  
* Information in match.tsv  
  
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold4138 | 0 | 2575 | KK249217.1 | 0 | 2575
Scaffold4139 | 2368 | 8532 | JHOM01041610.1 | 0 | 6164
Scaffold4140 | 0 | 3969 | KK249218.1 | 0 | 3969
  
* original BAM file  
  
    @SQ     SN:Scaffold4138 LN:2575 M5:2751c1c9b4731aae8db1e3f6aacb15d9     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
    @SQ     SN:Scaffold4139 LN:8532 M5:7c68096a6cbc2e46796e5a77f388e9dc     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
    @SQ     SN:Scaffold4140 LN:3969 M5:cf561bf80cef4ef9cde815c3aefec06c     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
  
* updated bam file  
  
    @SQ     SN:KK249217.1   LN:2575 M5:2751c1c9b4731aae8db1e3f6aacb15d9     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
    @SQ     SN:JHOM01041610.1       LN:6164 M5:7c68096a6cbc2e46796e5a77f388e9dc     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
    @SQ     SN:KK249218.1   LN:3969 M5:cf561bf80cef4ef9cde815c3aefec06c     UR:file:/Volumes/HD1/otau/i5kalignments/Otaur.scaffolds.fa
  

**CASE1:**  
New sequence is 100% match with old sequence  
* Information in match.tsv  
    
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold1 | 0 | 2968087 | NW_012161901.1 | 0 | 2968087  
  
* original BAM file  
  
    HWI-ST580:259:D191TACXX:6:2212:12148:97597      147     Scaffold1       47512   3       101M    =       47314   -299    TTTCTCCCAATGTATCCGGTTATTTGACCTCCGAGGGAGTGACCTATGACGTGGAGGGTCGTTGAATCCAGGGAAATTTCTACCATTCGGTTTAAAAGACC   #####A>33DCA>999DDCC@;55A95?B=ADFFFHHHGHHDHIIHGF@GFGGGCIGHGFJJIJFIIIHHIJJJJIHIHEFAJJJJJIHHHHHFFFFFBCB   AS:i:0  XN:i:0  XM:i:0  XO:i:0  XG:i:0  NM:i:0  MD:Z:101        YT:Z:UU NH:i:2  CC:Z:=  CP:i:47512      HI:i:0  

* updated bam file    
  
    HWI-ST580:259:D191TACXX:6:2212:12148:97597      147     NW_012161901.1  47512   3       101M    =       47314   -299    TTTCTCCCAATGTATCCGGTTATTTGACCTCCGAGGGAGTGACCTATGACGTGGAGGGTCGTTGAATCCAGGGAAATTTCTACCATTCGGTTTAAAAGACC   #####A>33DCA>999DDCC@;55A95?B=ADFFFHHHGHHDHIIHGF@GFGGGCIGHGFJJIJFIIIHHIJJJJIHIHEFAJJJJJIHHHHHFFFFFBCB   AS:i:0  XN:i:0  XM:i:0  XO:i:0  XG:i:0  NM:i:0  MD:Z:101        YT:Z:UU NH:i:2  CC:A:=  CP:i:47512      HI:i:0
  
**CASE2:**  
new sequence is a substring of the old sequence with 100% match
* Information in match.tsv  
  
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold4139 | 2368 | 8532 | JHOM01041610.1 | 0 | 6164  
  
* original bam file  
  
    CCRI0219:155:C2LNBACXX:1:2210:11347:56234       137     Scaffold4139    3375    50      49M     *       0       0       GGTGATCGGCCACACTGGGACTGAGACACGGCCCAGACTCCTACGGGAG       IJ2CFHGIIIJJDIIIIIIDHIIEIJIGIIJGGIHHE?;BEECCBCD;@       MD:Z:1A5A41     RG:Z:RG1        XG:i:0  NH:i:1  NM:i:2  XM:i:2  XN:i:0  XO:i:0  AS:i:-12        YT:Z:UU  
  
* updated bam file  
   
    CCRI0219:155:C2LNBACXX:1:2210:11347:56234       137     JHOM01041610.1  1007    50      49M     *       0       0       GGTGATCGGCCACACTGGGACTGAGACACGGCCCAGACTCCTACGGGAG       IJ2CFHGIIIJJDIIIIIIDHIIEIJIGIIJGGIHHE?;BEECCBCD;@       MD:Z:1A5A41     RG:Z:RG1        XG:i:0  NH:i:1  NM:i:2  XM:i:2  XN:i:0  XO:i:0  AS:i:-12        YT:Z:UU  
       
**CASE3:** 
  
part of the original sequence was converted into Ns  
* Information in match.tsv  
  
old_id | old_start | old_end | new_id | new_start | new_end
--- | --- | --- | --- | --- | ---
Scaffold1688 | 0 | 390 | KK246853.1 | 0 | 390
Scaffold1688 | 2775 | 4110 | KK246853.1 | 2775 | 4110
Scaffold1688 | 4670 | 5814 | KK246853.1 | 4670 | 5814
Scaffold1688 | 8337 | 8871 | KK246853.1 | 8337 | 8871
Scaffold1688 | 10333 | 11477 | KK246853.1 | 10333 | 11477  
  
* original bam file  
  
    CCRI0219:155:C2LNBACXX:2:1302:21100:79098       163     Scaffold1688    4       50      45M     =       88      151     CTGCAGCAAATCGTACCGATATCCGCATCAGGTCTCCAAGGTGAA   EFGF+<CGIJJGE<ABFBEGEHFF==D<FCFFFCFFGCGI;.@;A   MD:Z:45 RG:Z:RG1        XG:i:0  NH:i:1  NM:i:0  XM:i:0  XN:i:0  XO:i:0  AS:i:0  YT:Z:UU  
  
* updated bam file  
  
    CCRI0219:155:C2LNBACXX:2:1302:21100:79098       163     KK246853.1      4       50      45M     =       88      151     CTGCAGCAAATCGTACCGATATCCGCATCAGGTCTCCAAGGTGAA   EFGF+<CGIJJGE<ABFBEGEHFF==D<FCFFFCFFGCGI;.@;A   MD:Z:45 RG:Z:RG1        XG:i:0  NH:i:1  NM:i:0  XM:i:0  XN:i:0  XO:i:0  AS:i:0  YT:Z:UU