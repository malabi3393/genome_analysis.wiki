
**Read Quality Control.** A quality check was performed for the raw, unassembled DNA contigs, to ensure that the quality of the sequences is acceptable for further downstream analyses. Note that two paired, DNA samples were assessed (accession numbers SRR4342129, SRR4342133), meaning a total of four DNA files (two for each sample, one forward and one reverse read). Each quality check reported similar results, so this section will only report the results of SRR4342129 read 1 to avoid redundancy. 

Figure 1 shows the statistics outputted by FastQC. Of note, per sequence GC content (Figure 1E) and sequence length distribution (Figure 1H), rose a failure and a warning respectively. Per sequence GC content measures the GC content across the whole length of the sequences in the file, reports a mean, then compares the mean to a modelled normal distribution of GC content. A failure indicates a significant deviation from the modelled mean. According to FastQC documentation “Broader peaks may represent contamination with a different species” (“Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data”). This justifies the failure that arose, given that the sequenced being analyzed comes presumably from a multitude of species. A warning arose for “Sequence length distribution”, as all the sequences in the file are not of the same length. Again, this can be justified as the raw sequence data obtained from NCBI (accession number SRR4342129) is untrimmed, raw DNA. 

## FINISH THIS SECTION
**Metagenome Assembly.** Metagenomes were assembled for the two DNA sequencing paired-end reads, and a quality check was done to both of them with quast. Once again, both SRR4342129 and SRR4342133 reported similar statistics, so only the quast results from SRR4342129 will be reported. The high N50 (1388) suggests the 

**Binning.** A total of 58 bins were formed, 26 and 32 for metagenomes SRR4342129 and SRR4342133 respectively. The quality of the bins were assessed and filtered based on their completeness and contamination scores. Completeness assesses to what degree the bin represents a complete genome and contamination score the degree to which the DNA in the bin comes from an organism outside the one of interest. With that, the five bins of the highest quality were used for the rest of the downstream analysis (Table 1). 

**Functional Annotation.** For the highest quality bins, Prokka was used to determine what genes are in each bin. For each bin, the genes were filtered for count greater than five (Tables 2-6). For each bin, the most common gene was “hypothetical protein”, meaning that an open reading frame (ORF) has been identified, but there is no sufficient evidence in the database searched to map the ORF to a particular gene. This lack of evidence could indicate the discovery of a novel protein, or perhaps the gene has been discovered by previous researchers, but has not been well documented in the genomic database. 

**Differential Gene Expression.** BWA aligned the DNA samples to the RNA reads, and HTSeq counted the frequency of each expressed gene (Figure 2). For each bin, a majority of the genes were not aligned or contained no feature.  

**Taxonomic Assignment.** Phylophlan attempted to assign a taxonomy to each of the bins. Out of the 58 bins, 20 were assigned to a taxonomy (Table X). As for the rest of the bins, they are “close to an SGB not present in the SGB.Jan21 database”. Of the assigned bins, 15 of the bins were labeled as Proteobacteria, one as Firmicutes, one as Cyanobacteria and four as Actinobacteria.


## Figures and Tables 
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/8a1542d5-7419-4f46-ab92-c756da55dcd9)

**Figure 1.** Statistics reported for SRR4342129 read 1 where A: reported status for each statistic, B: Per base sequence quality graph, C: Per sequence quality score graph, D: Per base sequence content, E: Per sequence GC content, F: Per tile sequence quality, G: Per base N content, H: Sequence length distribution, I: Sequence duplication levels, J: Adapter content

**Table 1.** The best quality bins out of the 58 obtained from metagenomes SRR4342129 and SRR4342133. Titled according to the bin number and the metagenome the bin came from. Along with completeness and contamination, the total number of genomes, the mean contig length and the N50 is reported.  
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/87f300ca-2026-4ee4-ab8e-71ad73d28c2f)

**Table 2.**
![max-width: 10%](https://github.com/malabi3393/genome_analysis/assets/66332965/9b732454-119e-4d3f-98c0-99e3a4ae55bd)
**Table 3.**
![bin14_133genes](https://github.com/malabi3393/genome_analysis/assets/66332965/d92c3b83-d70c-4b80-8097-0a832523ff47)
**Table 4.**
![bin15_129genes](https://github.com/malabi3393/genome_analysis/assets/66332965/5736bfed-6c72-41a7-8c7e-7faebcb15aaa)
**Table 5.**
![bin15_133genes](https://github.com/malabi3393/genome_analysis/assets/66332965/a7a8b099-6c1a-4371-ad7d-f9987d67fa1a)
**Table 6.**
![bin17_133genes](https://github.com/malabi3393/genome_analysis/assets/66332965/98948ef0-ea76-4443-bdc2-c94278065ec9)

![heatmap](https://github.com/malabi3393/genome_analysis/assets/66332965/d1e5b6f2-2f1d-4f47-b338-f0ef4aa76c9b)
**Figure 2.**

**Table 7.** Taxonomic Placement
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/df344093-c58d-4482-a40c-1897635b0749)


