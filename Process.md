**15th of april** - The Canu run has finished and so has the FastQC Illumina run. I started the BWA run using the Illumina reads and the output from Canu. I used the fasta file containing the contigs from the Canu output as referens and the 1P and 2P Illumina reads. I have also tried to open the result from the FastQC run. I tried to open it through the terminal but I will try do download it first. 

**16th of april** - I downloaded the html result files to my local computer and opened them. The results lokked good I think. They are here in Github as well. 

**17th of april** - I converted the output from BWA from a sam file to a bam file using samtools. I also sorted and indexed the bam file with samtools because the Pilon documentation said so. Started the pilon run. 
I was wondering what all the different transcriptome files were so I read about them in NCBI and realized they are different part of the plant and also some RNA from Durio zibethinus Monthong. The untrimmed one is RNA-seq of Durio zibethinus Musang King: aril 1. 

**22 of april** - The output from 2_FastQC Illumina seems to look good. I tried to run Quast by a batch job but a got an error. 

**23 of april** - Managed to run Quast on the output from Canu using a reference genome. I also trimmed the untrimmed transcriptome file using Trimmomatic. 

**24 of april** - Ran FastQC on all the trimmed rna seq reads and also on the untrimmed rna to be able to compare is the trimming increased the quality. 

**4 of may** - Ran Star and started the Trinity run. Started created script for Maker. 

**5 of may** - Started running the first step in Maker2 since Trinity and was done. 

**21 of may** - It was a while ago I wrote. I had a lot of struggles with Maker2. First I got some errors that I did not understand so I tried a lot of things and checked a lot of files and then i decided to rerun the first maker run. Then I overcame that problem. I have now worked with other error and now the fact the my genome.ann and genome.dna files are empty. I have tried it all and now I will try to rerun it again. 

**22 of may** - The rerunning did not work. I now have started working with another pipeline. I have run GeneMark and now I am running Augustus. I have also prepped for HTSeq and DeSeq2. I have also worked a lot on writing on my wiki as I have been waiting to get help. Now I am hoping that this will work and that I have gotten results. 

**25 of may** - The last days I have followed another pipeline but met the same problems there. After a lot of searching for the cause of the problem I finally decided to move on with the output from the first maker run, without further training. I then performed the last steps (HTseq and DeSeq). I have found some genes that I am currently BLASTing. I am also working on finishing the wiki. 

**26 of may** - I have now finished the wiki and made the last conclusions from my results. 