I have chosen to work with scaffold 6. 

## 1_Canu
DNA assembly. Canu is specialized on PacBio reads. Canu does correction, trimming and assembly. In the assembly phase Canu orders the reads into contigs, generate consensus sequences and graphs of alternate paths. 
Input: Raw PacBio data. 
Output: Contigs and unitigs in different formats.  It is mainly the contigs I will use. 

## 2_FastQC Illumina
FastQC does quality controls check. This step is important for becoming aware of problems that might need to be considered in the next steps of the analysis. 
Input: Raw Illumina data. 
Output: Report in html format. 

**Questions**
- A fastq file starts with @ and is followed by a sequence identifier. The next line contains the raw sequence. The third line starts with a '+' and is (optionally) followed by the same sequence identifier. The fourth line contains one character for each letter in the sequence and encodes the quality values. 
- 

## 3_BWA
Input: Contigs as fasta file from the Canu run + raw Illumina data 1P and 2P. 
Output: A sam file with mapped short reads. 

## 4_Pilon
Input: Contigs fasta file from the Canu run + sorted and indexed bam file from BWA
Output: Fixed assembly

## 5_Quast_DNA
Input: Referense genome of scaffold + output contigs fasta file from Canu. 
Output: 

## 6_Quast_Pilon

## 7_Trimmomatic

## 8_fastQC_rna

## 9_fastQC_untrimmed

## 10_star