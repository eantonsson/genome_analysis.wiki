**15th of april** - The Canu run has finished and so has the FastQC Illumina run. I started the BWA run using the Illumina reads and the output from Canu. I used the fasta file containing the contigs from the Canu output as referens and the 1P and 2P Illumina reads. I have also tried to open the result from the FastQC run. I tried to open it through the terminal but I will try do download it first. 

**16th of april** - I downloaded the html result files to my local computer and opened them. The results lokked good I think. They are here in Github as well. 

**17th of april** - I converted the output from BWA from a sam file to a bam file using samtools. I also sorted and indexed the bam file with samtools because the Pilon documentation said so. Started the pilon run. 
I was wondering what all the different transcriptome files were so I read about them in NCBI and realized they are different part of the plant and also some RNA from Durio zibethinus Monthong. The untrimmed one is RNA-seq of Durio zibethinus Musang King: aril 1. 

**22 of april** - The output from 2_FastQC Illumina seems to look good. I tried to run Quast by a batch job but a got an error. 

**23 of april** - Managed to run Quast on the output from Canu using a reference genome. I also trimmed the untrimmed transcriptome file using Trimmomatic. 

**24 of april** - Ran FastQC on all the trimmed rna seq reads and also on the untrimmed rna to be able to compare is the trimming increased the quality. 

**4 of may** - Ran Star and started the Trinity run. Started created script for Maker. 

**5 of may** - Started running the first step in Maker2 since Trinity and was done. 