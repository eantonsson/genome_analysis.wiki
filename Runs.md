I have chosen to work with scaffold 6. 

**1_Canu**
Input: Raw PacBio data. 
Output: Contigs and unitigs in different formats.  

**2_FastQC Illumina**
Input: Raw Illumina data. 
Output: Report in html format. 

**3_BWA**
Input: Contigs as fasta file from the Canu run + raw Illumina data 1P and 2P. 
Output: A sam file with mapped short reads. 

**4_Pilon**
Input: Contigs fasta file from the Canu run + sorted and indexed bam file from BWA
Output: Fixed assembly