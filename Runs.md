**I have chosen to work with scaffold 6. **

**Bellow I have written about every analysis I have done, its input and output, some information about the software and some comments. I have also answered the questions that were relevant. Some general questions were the same for different softwares so if the answer was the same they have only been answered once.** 

## 1_Canu
DNA assembly. Canu is specialized on PacBio reads. Canu does correction, trimming and assembly. In the assembly phase Canu orders the reads into contigs, generate consensus sequences and graphs of alternate paths. 

`Input:` Raw PacBio data. 

`Output:` Contigs and unitigs in different formats.  It is mainly the contigs I will use. 

**Comments and results**

The first part of Canu is trimming of the reads. Looking at the report that it outputed from the software I get the information that 266898 reads were processed in the trimming step. 

Further analysis of the quality of this run and some interesting results from it can be found under the step 5_Quast_DNA. 

**Questions**
- What information can you get from the plots and reports given by the assembler (if
you get any)?

Canu gives a report as an output, this report includes information about the trimming and correction steps, for example number of reads that were deleted versus kept. The software also outputs different files containing reads and contigs after the different stages in the run. You also receive graphs with for example positions of unitigs. 

- What intermediate steps generate informative output about the assembly?

Correction, trimming and untigging are the main steps that generate output in Canu. 

- How many contigs do you expect? How many do you obtain?

I expected as many contigs as they got in the article (which was one) but I realised, of course, that there could be variations. I received 981 contigs from my run. 

- What is the difference between a ‘contig’ and a ‘unitig’?

The difference between a contig and a unitig. A contig consists of a set of reads that overlap creating a consensus region and a layout including all the reads leaving no gaps. A contig consists of one or more unitigs. A unitig is a special kind of contig. Ideally it is fully consistent with all the data but it can just be consistent with most of the data. 

- What is the difference between a ‘contig’ and a ‘scaffold’?

The difference between a contig and a scaffold. Scaffolds is built up of contigs and gaps so the scaffolds are longer. A scaffold has put the contigs in the right order (as well as including gaps) creating a longer sequence. 

- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

K-mers are subsequences with length k. The length of the k-mers you use will affect the assembly. The ideal length depends on the read length and depth and on the sequence compelxity. Long k-mers are good for higher read depths. The consequence if you use too long k-mers is that the low read depths will not get assembled at all since there will not be enough present to find the overlap. If the k-mers are too short there is a risk that things gets joined together even tough they should not. A good thing could be to try different lengths and see what gives the best result. 

- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?

The read-correction step does, as it sound, a correction before the assembly. Canu looks for high error overlaps and generates corrected sequences. 

- How different do different assemblers perform for the same data?

The results could be quite different given that they use different algorithms.

- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?

I can only see AGTC in my assembly. 

## 2_FastQC Illumina
FastQC does quality controls check. This step is important for becoming aware of problems that might need to be considered in the next steps of the analysis. 

`Input:` Raw Illumina data. 

`Output:` Report in html format containing graphs and tables. 

**Comments and results**

**Questions**
- What is the structure of a FASTQ file?

A fastq file starts with @ and is followed by a sequence identifier. The next line contains the raw sequence. The third line starts with a '+' and is (optionally) followed by the same sequence identifier. The fourth line contains one character for each letter in the sequence and encodes the quality values. 

- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?

As mentioned the quality of the data is stored as a character for each letter in the sequence. Paired end reads are often provided as two fastq files so you should in that case have two files (for example R1.fastq and R2.fastq). In the ID on the first row (starting with @) you should also see information about the pair. As I can see in my output I have SRR6058604_scaffold_06.1P_fastqc.* and SRR6058604_scaffold_06.2P_fastqc.*

- How is the quality of your data?

Over all my data seems to be quite good. Starting with the "base per sequence quality" the whole graph is in the green area. The "per sequence GC content" shows that there is no contamination in the sample since there is only one peak. Something that I can see is that the content T and A is higher than the content of G and C and FastQC gives me a warning about this.  I also get a warning about the sequence length distribution saying all sequences are not the same length. 

- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

Some libraries create these biases automatically since they use random hexamers as primers. Since I also see the same GC content in the paper I do not think it will affect the rest of the analysis. 

## 3_BWA
BWA was used to map Illumina reads against the primary assembly genome. This is done to figuring out in what order the reads should be in and where on the whole genome so that they together can form a genome sequence. These mapped short reads will later be used to correct the DNA assembly from Canu. Under this step I also used samtools to convert the SAM file into a BAM file since BAM format was needed in the Pilon step. Samtools is a set of tools for post-processing alignments and interacting with the. I used it to convert between formats, to sort the alignments and then finally to index them. 

`Input:` Contigs as fasta file from the Canu run + raw Illumina data 1P and 2P. 

`Output: `A sam file with mapped short reads. 

**Comments and results**
The BWA software does not output any information about the run, other than the result. I will, tough, evaluate the assembly after the next step (Pilon) where I use the BWA output. 

**Questions**
_Samtools_

- What is the structure of a SAM file, and how does it relate to a BAM file?

A SAM file is in tab-delimited text format. It has a header section (this is optimal) and an alignment section. Only the header section starts with an @. The alignment lines has 11 fields with information about the alignment, for example mapping position, template length and read quality. There is also a variable number of optional lines with information specific for the aligner. BAM is the compressed binary version of SAM and cannot really be interpreted by humans. 

- What is the structure of vcf and bcf files?

VCF is a text file. It is the standard for storing variant data. VCF contains lines of meta-data and a header line apart from the data lines. The data lines contains information about a position in the genome. BCF is the binary version of VCF (a bit like BAM and SAM), it contain the same information.

## 4_Pilon
Pilon was used to improve the draft assembly from Canu. Pilon can find inconsistencies between the long reads assembly and the mapped short reads. The purpose of this was just to improve the assembly. Later the assemblies before and after this step was evaluated using Quast. 

`Input:` Contigs fasta file from the Canu run + sorted and indexed bam file from BWA

`Output:` Improved assembly. 

**Comments and results**

The analysis of the corrected assembly from Pilon was, again, done using Quast. The most relevant results are presented under 6_Quast_Pilon.

## 5_Quast_DNA
Quast evaluates how good an assembly is by using a reference genome. The software gives an output in different formats, I will be using the one in html. It shows some statistics and graphs. 

`Input:` Referense genome of scaffold + output contigs fasta file from Canu. 

`Output:` Report in different formats, for example html. 

**Comments and results**

The N50 value of the assembly was calculated to be 380 819 and the N75 value was 24 321. That is quite good since it means that there are quite long contigs, which is what we want. Though, it would be better to look at the NG50 value since it takes the the reference length into account. The NG50 value is 546 284 and the N75 354 531 which is even better. 

The GC content is 30.97% and the GC of the reference is 30.98%. The total number of contigs in the assembly is 981. 

A quite big difference between my assembly and the reference genome is the total length. The reference's length is 26 551 601 base pairs and my assembly's is 37 535 021 base pairs. It is hard to say what this could be due to. I will come back to this question after the correction in Pilon has been done to see if the difference has increased.  

**Questions**
- How does your assembly compare with the reference assembly? What can have
caused the differences?

I have written about this above. 

- Why do you think your assembly is better/worse than the public one? 

Probably my assembly is a bit worse then the reference. I think that my assembly could be a bit better if I laid some time on optimizing the settings for my run. No I just went with the basic settings, more or less, since I am not very experienced yet. I could do some more research and try to use more of the things that Canu can offer. But I think that my assembly is good enough for being able to do my project.  

## 6_Quast_Pilon
The same analysis was done after the correction with Pilon do show is the correction has been efficient.
 
`Input:` Referense genome of scaffold 6 + output contigs fasta file from Pilon. 

`Output:` Report in different formats, for example html. 

**Comments and results**

Comparing the Quast reports from run 5 and 6 it is possible to see that, for example, the number of mismatches has decreased after the improvement was done. Long read technologies (PacBio in this case) has higher error rate than short read technologies (Illumina in this case). This could be an explanation of how Pilon managed to correct the draft assembly using short reads. 

The NG50 value from this run was calculated to be 546 201 and the N75 value 354 321. The number of contigs is still the same but according to the NG values the contigs are a little bit shorter. This could be due to the fact that Pilon makes changes with the ambition to improve the assembly. I did not, though, use the option that allows Pilon to open up gaps so that is most likely not what it has done. There could be smaller changes to the contigs. 
For example, the software makes deletions if the majority of the valid reads support the change. Pilon identifies regions in the assembly where there is sufficient evidence that the assembly does not match the reference. 

The length of the assembly is now 37 518 283 base pairs, in other words it has not changed much. At least the difference has decreased and not increased. The differences can, once again, have to do with the settings. Creating the reference assembly the software that was used might have had higher thresholds for accepting contigs or lower threshold for deleting/not accepting sequences that did not have enough evidence. It is always a balance between discarding too much and accepting false results. The best way to solve problems like these is to test different settings and evaluate the result critically. 

**Questions**
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

The N50 value is the contig length such that, using equal or longer contigs, sum up to 50% of the bases in the assembly. A high N50 means long contigs and few contigs and we want that. As an example a genome with a lot repetitive parts or reads with low quality would generate a low N50 value. It could also be for example N90 with the same logic. The N* measurement is not ideal though, the NG* value also takes the length related to the real genome (reference genome) length into account. Comparing N* values between two genomes with different genome size is not really useful.  

- How does your assembly compare with the reference assembly? What can have
caused the differences?

The GC content of the reference is 30.98 % and this exact percentage is reached after Pilon (the GC content was 30.97% before Pilon). The image bellow shows the graph of GC content. The red line is my assembly and the dotted black is the reference. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/quast.png]]

- Why do you think your assembly is better/worse than the public one?

Just as mentioned in the 5_Quast_DNA section I think my is worse. I could do some more optimization when running the software to find the options that is best fitted. 

## 7_Trimmomatic
Trimmomatic trims, crops and remove adapters from Illumina data. 

`Input:` Untrimmed RNA seq (from SRR6040095, Musang King aril 1).

`Output: `The same RNA seq, trimmed. 

**Comments and results**
I only used LEADING and not TRAILING and SLIDINGWINDOW. This, of course, could have affected the results but probably not to have too much effect to the finish product since it is only from one tissue. I will not choose this tissue for the differential expression step due do this miss. 

**Questions**
- How many reads have been discarded after trimming?

0.00 % were discarded in the trimming. 

- How can this affect your future analyses and results?

This is probably much too few. In the next step, which is the alignment, the reads will not just be mapped to the genome if they are incorrect. I will then only use one sequence for the annotation and then only two for the differential expression. So this will not effect that much more. 

- How is the quality of your data after trimming?

The quality is not very good. Much has not happened which makes sense since no reads were discarded. Looking at the "per base sequence quality" one can see that the quality of the bases is good at the beginning of the sequence but that it is on the red fields in the end of the sequence, which means that is poor quality. The graph over GC content shows at least two peaks whereas the reference assembly only has one. This makes it look like some kind of contamination.

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: It cuts bases off the start of the read. 
TRAILING: It cuts bases off the end of the read. 
Both these options works with a threshold for quality. 
Since I only used the LEADING option and not TRAILING it makes sense that the start of the reads looks good but not the ends, as mentioned in the previous question. 
SLIDINGWINDOW: It performs a sliding window approach meaning it reads the whole read and clips the read if the quality inside the window is bellow the threshold. 

## 8_fastQC_rna
To assess the quality of the raw RNA seq data I used FastQC. 

`Input:` The trimmed RNA reads (all tissues). 

`Output:` Report in html format containing graphs and tables. 

**Comments and results**

**Questions**
- How is the quality of your data?

Over all the quality is quite good. All the tissues also show similar results, there is not really any tissue that stands out except for the RNA read data that I trimmed myself, SRR6040095. I have written about this in the section 7_Trimmomatic. All the other tissued has their "per base sequence quality"-graphs on the green area, which is good. The tissues SRR6156066, SRR6156069 and SRR6040094 fail or get warnings on the "per sequence GC content", the other tissues pass. 

The images bellow show examples how the different per base sequence quality-plots looked like. The first one is SRR6040092 and the second is SRR6040095. It is a clear difference and, as mentioned in 7_Trimmomatic, the quality of SRR6040095 decreases at the end. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/SRR6040092_scaffold_06.1P.trimmed.fastq.png]]
**SRR6040092**

[[https://github.com/eantonsson/genome_analysis/blob/master/images/SRR6040095_scaffold_06.1P.trimmed.fastq.png]]
**SRR6040095**

Here is another set of images. These show the per sequence GC content-graphs from the tissues SRR6040092 and SRR6040094. Once again to show the differences between the different samples and how the quality varies, as described. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/SRR6040092_gc.png]]
**SRR6040092**

[[https://github.com/eantonsson/genome_analysis/blob/master/images/SRR6040094_gc.png]]
**SRR6040094**

- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

Since I will not move on with every tissue the most important step will be to choose the a good tissue to proceed with. I could for example try to avoid SRR6156066, SRR6156069 or SRR6040094. I think this is the best way to avoid problems in further analysis but it is hard to say at this stage. If I have to choose some of these tissues it could effect the result but the most important thing is to have this in mind before drawing biological conclusions. Problems that can occur is for example that it cannot map to the genome and therefore not find any genes. This will also output 0 counts in HTSeq and it is then not possible to do a differential expression analysis on that sample. 

## 9_fastQC_untrimmed
To be able to compare if the trimming had increased the quality of the RNA data (from SRR6040095, Musang King aril 1) I used FastQC to asses the quality on the raw data. 

`Input:` The untrimmed RNA reads (only one tissue was untrimmed). 

`Output: `Report in html format containing graphs and tables.  

**Comments and results**
I looked at the results from the raw data and compared it to the trimmed data. Overall it did not look very good. The "per sequence quality score", though, was good even before the trimming was done. The GC content was as bad both before and after and so were "per base sequence quality". I have written more about this under the section 7_Trimmomatic. 

## 10_star
Star was used to map RNA-seq reads using the genome assembly as a reference. It was used instead of Tophat, which was first planned. Star will map the reads to the genome. 

`Input:` The output from Pilon and the trimmed RNA reads from all tissues. 

`Output: ` Aligned RNA from each tissue in separate files. 

**Comments and results**
Star outputs Log.final.out files that summarize mapping statistics from the job. There is one file fore each tissue.  

**Questions**
- What percentage of your reads map back to your contigs? Why do you think that
is?

Bellow is a table with the percentage of mapped reads for each of the different tissues. 

| Tissue  | Uniquely mapped reads % |
| ------------- | ------------- |
| SRR6040092  | 91.24%  |
| SRR6040093  | 89.33%  |
| SRR6040094  | 83.64%  |
| SRR6040095  | 0.00%  |
| SRR6040096  | 89.07%  |
| SRR6040097  | 91.29%  |
| SRR6156066  | 87.49%  |
| SRR6156067  | 84.23%  |
| SRR6156069  | 87.55%  |

Bellow the number of unmapped reads for each tissue are presented. The reads have not been mapped since they were too short. No reads were unmapped due to too many mismatches. Some reads were unmapped due to other reasons. The largest number of unmapped reads are due to the reads being to short, therefore these number are presented in this table. 

| Tissue  | Number of reads unmapped: too short |
| ------------- | ------------- |
| SRR6040092  | 20098  |
| SRR6040093  | 16458  |
| SRR6040094  | 31274  |
| SRR6040095  | 0  |
| SRR6040096  | 25299  |
| SRR6040097  | 20481  |
| SRR6156066  | 21499  |
| SRR6156067  | 32222  |
| SRR6156069  | 27713  |

- Do you see big differences between replicates?

The major difference is the SRR6040095 tissue, the tissue that I trimmed myself. This tissue got the value zero on all the output statistics. This is another proof of the fact that the trimming was done poorly. 

## 11_Trinity
Trinity is an assembler for transcript sequences from Illumina data. It provides a robust de novo reconstruction of transcriptomes from RNA-seq data. 

`Input:` The output from Star sorted and converted into BAM. Only the SRR6040092 tissue.  

`Output: ` Assembled transcriptome. 

**Comments and results**
Trinity does not really output any report or graphs that can give information about the intermediate steps or the final result. 

The reason why I chose SRR6040092 was that it had okey results both in FastQC and in Star and I only needed one tissue due to storage limitations. 

## 12_Maker2
Maker2 is a structural annotation pipeline. It runs multiple gene callers and, based on collective evidence, it creates consensus predictions. 

`Input:` A proteome of a closely related species (I used the proteome of Gossypium raimondii), the output of Pilon and the output from Trinity. 

`Output: `
**Comments and results**
I really had some struggles with running maker. For the second run the genome.ann and genome.dna was empty. I tried running maker2zff with different threshold and also without filter with the -n flag but it all was without success. I looked through my generated files to make sure everything in the stage before has gone well and it looked like it had. I then decided to follow another pipeline, https://github.com/sujaikumar/assemblage/blob/master/README-annotation.md?fbclid=IwAR00K2kX40Ruluw4xSNOeyM8JonW0roGB15iWhBjmEANF0iNqgnFrqFhjY0, since I did not what else to do. 

So I followed this pipeline and ran GeneMark, Augustus and maker again to train it but after the second run of maker I did not got empty results files. The gff3_merge script gave me an empty file as output. So I had tried a lot of different things to solve this problem and I read a lot about would could have been wrong but did not manage to find a solution. So, I decided to move on to the next step in my project using the output from my first maker run to be able to get some results at least. 

I am aware that this probably will effect my final result but the most important thing is that I keep this in mind before drawing conclusions. If I would do this again I would probably try to use another reference in maker and maybe run more quality assessments on the output from the steps before. 

**Questions**
- What types of features are detected by the software? Which ones are more reliable
a priori?

Maker2 is supposed to detect genes. 

- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

As mentioned, I did not detect any genes from the second maker run. From the 

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

Eukaryotic genomes contains more repetitive sequences which makes annotation a bit more complicated. This also has to do with the fact that eukaryotes have to do with post transcriptional modifications and alternative splicing. 

- How can you evaluate the quality of the obtained functional annotation?

One can map it back to the genome and see how that looks. 

- How comparable are the results obtained from two different structural annotation
softwares?

It is not totally comparable since different softwares works differently but it can be good to use multiple softwares be able to evaluate the results by comparing them to each other. 

## 13_Htseq
Htseq is a software for counting reads in features. 

`Input:` The out from Star and the output from the first run in maker2. All tissues. 

`Output: ` A count.txt file for each tissue. 

**Comments and results**
I thought that I could just as well run all tissues if I wanted to do multiple comparisons. 

The SRR6040095 count file is totally empty. I knew before that the quality of this file was not very good but I did not think it would effect the results this much. 

**Questions**
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?

The counts varies from 0 to maybe maximum 5000 but usually around 100-300. Most of the genes have a count that at least is below 10 and quite many have the count 0. When studying if the genes are expressed I will look at the values relative to each other. 

## 14_DeSeq2
DeSeq2 is an R package. Its purpose is to estimate variance-mean dependence in count data and test for differential expression based on a model that uses the negative binomial distribution. 

`Input:` Output from htseq. Only the tissues SRR6040092 SRR6040094 SRR6040096 SRR6040097 SRR6156066 SRR6156067. 

`Output: ` Different graphs and plots. 

**Comments and results** 

### Aril vs aril
I wanted to compare aril 1, 2 and 3 in both the cultivars but since the count file from SRR6040095 (aril 1) was totally empty I could not use this. Therefore I also chose to remove the aril 1 from the Monthong. I chose to compare the different cultivars to be able make some comparisons to the article and also because the goal of this project was to learn more the Durian fruit I and I thought that analyzing the aril would be the most interesting.

If I would do this again I would try to include SRR6156069 as well to see if these results were better. 

_MA-plot_

The y-axis shows log fold change (A) and the x-axis shows log of the mean of expression counts (M). If there wasn't any difference between the two cultivars all the dots would be at y=0 (since log(1)=0). If the gene was upregulated it would have a positive y-value and the opposite if it was downregulated.  As you can see in my plot (seen bellow) some genes seems to be the same in both Musang King and Monthong but I would say it is not the majority. A lot of genes differ. It is hard to say if this is due to the sample preparation or (more likely) the analysis steps I have performed or if it is an actual different between the cultivars. I think one could guess that there, at least, is some differences in the different aril since we see a lot of dots that is not on 0. 

The red dots in the plot is the genes that has an adjusted p-value below 0.1. There are not that many, which is not very good, but they seem to be far from y=0 which is another (more reliable) proof that there are differences between the cultivars. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/MA-plot.png]]

I also chose to do a MA-plot for the shrunken log2 fold changes since this was supposed to remove noice from low count genes that were associated with log2 fold changes, which is more useful. The result was a bit confusing (the plot is shown below). Here it looks like there is no difference at all between the cultivars (except maybe two genes). 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/shrunken_MA-plot.png]]

_Volcano plot_

I also chose to do a volcano plot, shown below. The green dots are the genes that have adjusted p-value under 0.1 and log2fold change over 1 or under -1. This is quite similar to the MA-plot but I wanted to visualize it in yet another way. The x-axis is the log2fold change and the y-axis shows the p-value. We can see that it is quite similar to the MA-plot and I can draw the same conclusions. That the gene with good adjusted p-values shows on a difference between the cultivars. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/volcano-plot.png]]

_PCA plot_

I also ran a PCA on the samples. The plot if shown below. There is a high variance in PC1 and the samples of group 2 (Monthong) are quite far from each other. Ideally the different groups would be close to each other, which is not the case here. It is hard to say what the reason for this is. I went back to the analysis of the different samples (SRR6040092 and SRR6040097) earlier in my project. Both of these samples had pretty good quality from the beginning so it might have been due other factors in the recent analysis. The two groups can, though, be separated by a straight line so there could just be variation within the arils that causes this. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/PCA-plot.png]]

_P-values_

I had only 4 genes that had an adjusted p-value under 0.1 and these 4 genes' adjusted p-values were also under 0.05. I chose to go with the adjusted p-values since it is to prefer. These small amount of genes that can be considered statistically significant are, of course not, what I would have wished but since I have had some struggles with Maker2 I had not expected perfect results. 

_The genes_ 

Below the BLAST hits for the genes with an adjusted p-value bellow 0.05 are presented. I have only chosen to show the top result, the hit with highest identity percent. 

| Log2 fold change | Adjusted p-value | Name | E-value | Identity | Accession number | Maker name |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| -7.806  | 2.97e-05 | oleosin 1-like [Durio zibethinus] | 1e-72 | 100.00% | XP_022736886.1 | tig00000098-gene-4.44 |
| -9.720  | 2.05e-05  | uncharacterized protein LOC111289839 isoform X1 [Durio zibethinus] | 2e-139 | 100.00% | XP_022736919.1 | tig00000325-gene-0.31 |
| -12.00 | 1.84e-07 | elicitor-responsive protein 3-like [Durio zibethinus] | 3e-56 | 98.86% | XP_022738845.1 | tig00002557-gene-2.1 |
| 11.55 | 3.86e-07 | uncharacterized protein LOC111290962 [Durio zibethinus] | 4e-55 | 100.00% | XP_022738217.1 | tig00002572-gene-3.34 |

What is fascinating is that all (even though there were only 4) genes that were statistically significant match best with a protein from the durian fruit. Two of the proteins are uncharacterized. Oleosin is a structural protein found in plants, which makes sense. The protein seems to be a part of stabilizing the plats organelles so the reason for the differences in the cultivars are a bit unclear. Maybe they use different types of stabilizing proteins. The elicitor-responsive protein seem to play a role in plant defense signaling so the reason why we find this gene seem reasonable. 

All these genes seems to come from the article that I was supposed to remake. This is not surprising since I the raw data I used came from the article. 

### Aril vs. leaf
I also chose to do one more differential expression analysis. The second time between the aril (SRR6040094 and SRR6040097) and the leaf (SRR6040092) within the Musang King cultivar. I was hoping to find genes that were unique for the aril and maybe gave the fruit its distinctive character. For example, I thought, a gene that is a part of generating a very strong smell would be upregulated in the aril but not in the leaf. 

Overall this analysis gave much more interesting results. The reason for this could be that I did not use aril 1 in the comparison between the two cultivars and that the analysis would have been better with one more replicate. Though, I only used one replicate for the leaf (since there were not any else). It could also be that there actually is bigger differences between the aril and the leaf than between the arils of the different cultivars. That is actually what I would have expected. Since a leaf of the fruit is quite different from its aril. There are different shapes, different colors, different structures, they taste and smell different. So i is very likely that there are differences between the aril and the leaf, just as my analysis tells me. 

_MA-plot_

There are much more statistically significant genes here in this MA-plot (see below). Apart from that the distribution looks quite the same. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/MA-plot_al.png]]

Looking at the MA-plot for the shrunken log2 fold changes it is better compared to the aril vs. aril comparison. When removing the noice there are still proof of differences between the aril and the leaf. More genes has "gathered" close to the y=0 line but there are still a lot of significant genes that shows on differences between the tissues. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/shrunken_MA-plot_al.png]]

_Volcano plot_

The volcano plot, again, says the same thing as the MA-plot more or less. I sat the cutoff for adjusted p-value to 0.1 here as well and the absolute value of the log2 fold change over 1 and there are many genes that meet this criteria. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/volcano-plot_al.png]]

_PCA plot_

There is not very much to say about the PCA plot since I only had one replicate of the leaf. At least it is very clear to see that the groups are far from each other and that they easily can be separated by a line. Again the variance in PC1 is bigger than in PC2. The reason for the distance between the samples is the aril group could, again be due to variance between the samples. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/PCA-plot_al.png]]

_P-values_

There were 447 genes with an adjusted p-value under 0.05 and 640 genes with its adjusted p-values under 0.1. 

_The genes_ 

The same things as in the aril vs. aril analysis has been done here but since there were a lot more significant genes I only choose some of them to BLAST. I chose the three with the highest log2 fold change value and the three with the lowest log2 fold change. 

| Log2 fold change | Adjusted p-value | Name | E-value | Identity | Accession number | Maker name |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 9.94  | 2.89e-05 | UDP-Glycosyltransferase superfamily protein [Theobroma cacao] |2e-52 | 67.39% | EOY22033.1 | maker-tig00000165-gene-4.27 |
| 9.60  | 6.75e-05  | abscisic acid 8'-hydroxylase 1-like [Durio zibethinus] | 0.0 | 100.00% | XP_022738135.1 | maker-tig00000191-gene-3.52 | 
| 9.47 | 1.70e-08 | uncharacterized protein PAM68-like [Durio zibethinus] | 7e-129 | 100.00% | XP_022737583.1 | maker-tig00000035-gene-5.31 |
| -16.7 | 1.84e-09 | oleosin 1-like [Durio zibethinus] | 1e-72 | 100.00% | XP_022736886.1 | tig00000098-gene-4.44 |
| -14.6 | 4.77e-07 | elicitor-responsive protein 3-like [Durio zibethinus] | 3e-56 | 98.86% | XP_022738845.1 | tig00002557-gene-2.1 |
| -14.1 | 5.38e-07 | hypothetical protein CCACVL1_13331 [Corchorus capsularis] | 6e-24 | 72.60% | OMO79894.1 | tig00000219-gene-4.54 |

Some of the proteins are the same as in the comparison between the aril in the two cultivars. These are the oleosin and elicitor-responsive protein. I would say that it is reasonable that I found these genes here aswell. Say, for example, that Oleosin is lowly expressed in the Musang king aril, both compared to the Monthong aril but also compared to the Musang king leaf. Maybe the Musang King has an own way of creating a structure that is specific for the cultivar and that is only found in the aril (not the leaf, since the structure of leaves and arils often are different). That could actually be the case. 

One protein is from the Cacao plant, which is a closely related species to Durian so finding it here is expected. I could be that this protein has the same function in Durian as in Cacao and also looks almost the same in both species (it only has the sequence identity 67% so it is not totally the same but it could have changed when evolving in different species). This protein is UDP-Glycosyltransferase superfamily protein. I found an article (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4809296/) that says that UDP-glycosyltransferases were found to be a part of the of the in vitro biosynthesis of astringent taste compounds in tea plants. So, say this protein is involved in the pathway that gives Cacao its taste it could just as well be the case for Durian. The taste in the Durian fruit is very sharp and I am assuming that it is not the same in the leaf. Therefore it makes sense that we see differences in expression here. 

The paper that I am basing my project on (The draft genome of tropical fruit durian (Durio zibethinus)) says the researchers found differences between the fruit parts of the Durian compared to non-fruit parts (such as leaf). These differences in regulation was mostly associated with sulfur, ripening, and flavor related pathways. This goes in line with what I found about the UDP-Glycosyltransferase superfamily protein. 

One of the genes is from white jute (Corchorus capsularis) which is not too far from Durian. The protein could also be in Durian and have a similar function (an important function since the gene is conserved) but in this case BLAST says that it is a hypothetical protein so I do not know that much more about it. 

The abscisic acid 8'-hydroxylase seems to be a part of carotenoid biosynthesis. Carotenoids are pigments that give yellow, orange or red color. Since the color of the Durian fruit is different from its leaf it makes sense that this gene should be up-regulated in the aril compared to the leaf. This, though, is not mentioned in the article that the project is based on. 

An uncharacterized PAM68-like protein from the Durian itself is also found. PAM68 is a membrane protein that can be found in eukaryotic thylakoids which would make sense if it was up-regulated in the leaf. But if I assume that both 8'-hydroxylase and UDP-Glycosyltransferase is up-regulated in the fruit it looks like this PAM68-like protein is too. Maybe this protein is not exactly as PAM68, it might be a membrane protein but not just in thylakoids, it can be a part on the membrane in the fruits peel or something. 

**Questions**
- If your expression results differ from those in the published article, why could it be?

I have written about the differences and similarities. The fact that there is differences between my and the article's results is expected. We have not used the same softwares and not the same settings and options. They are probably also more experienced in the field than I am so of course experience has to be taken into account.

- How do the different samples and replicates cluster together?

This can be seen in the PCA-plot above. 

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

One of the proteins I have BLASTed was called "hypothetical protein". This is a protein who has not been experimentally proved that it is expressed in vivo but who's existence has been predicted.   

- What effect and implications has the p-value selection in the expression results?

The p-value has to do with statistical significance. It is the probability of obtaining a result at least as extreme as the result that you actually obtained. It is important to have p-value or other statistical measures in mind before drawing biological conclusions. 

- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?

The q-value is the adjusted p-value. Q-values has been adjusted for the false discovery rate. P-value, on the other hand, means probability of a false positive on a single test. I chose to use q-value to decide on my results significance since it tend to be better for a lot of smaller samples, which this project had (along with many other genomics projects). 

- Do you need a normalization step? What would you normalize against? Does
DESeq do it?

DESeq does the normalization step for you. It calculates geometric mean for each gene in all samples and then divides the count for each gene in each sample with this mean. 

- What would you do to increase the statistical power of your expression analysis?

I could have used more replicates. I could have done the trimming of SRR6040095 again with other setting so that I could use one more aril sample (at least for the aril to aril comparison). It would also have been good to have one more leaf sample in my aril vs. leaf analysis. 

## 15_MUMmerplot
I chose to run one more quality assessment of my genome assembly outputed from Pilon. This time I did it using MUMmerplot. 

`Input:` Reference genome and my corrected genome assembly (from Pilon). 

`Output: ` Graph with information about the quality of the assembly. 

**Comments and results** 
[[https://github.com/eantonsson/genome_analysis/blob/master/images/mummer_pilon_assesment.png]]

This is the graph that MUMmerplot outputs. The x-axis shows the reference contigs and the y-axis my contigs. The dots represents the maximal unique matches (MUMs) between the two sequences. The red dots are the forward MUMs and the blue one are the reversed. A line of dots with the slope +1 tells us that there is a segment of conservation between the sequences. This is, more or less, what we can see in this image. It is a somewhat straight line and this shows that my assembly is similar to the reference genome, which is good. Again, I think that my assembly is worse then the reference and I think this could be solved by optimizing the options in Canu and Pilon when running the analysis. 

## Conclusion
During this project I have met some challenges along the way. Some steps could have been performed differently (like the trimming of SRR6040095) and some could need even more time and effort (like the Maker2 step). I have, though been able to perform all the planned analyses and have gotten results that could be compared from those in the article. I found some interesting genes who's biological meaning could be discussed. I am aware of the deficiency of the project and can therefore not be sure about my biological conclusions. If I would redo the project I could spend even more time on finding the optimal setting and parameters for each software and try different alternatives. I have, though, gained insight in a bioinformaticians way of working and the fruit Durian. 
