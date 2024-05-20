**Read Quality Control.** A quality check was performed for the raw, unassembled DNA contigs, to ensure that the quality of the sequences is acceptable for further downstream analyses. Note that two paired, DNA samples were assessed (accession numbers SRR4342129, SRR4342133), meaning a total of four DNA files (two for each sample, one forward and one reverse read). Each quality check reported similar results, so this section will only report the results of SRR4342129 read 1 to avoid redundancy. 
Figure 1 shows the statistics outputted by FastQC. Of note, “Per sequence GC content” and “Sequence Length Distribution” rose a failure and a warning respectively. Per sequence GC content measures the GC content across the whole length of the sequences in the file, calculates the mean, then compares the mean to a modelled normal distribution of GC content. A failure indicates a significant deviation from the modelled mean. According to FastQC documentation “Broader peaks may represent contamination with a different species” (“Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data”). This justifies the failure that arose, given that the sequenced being analyzed comes presumably from a multitude of microbial species. 
A warning arose for “Sequence length distribution”, as all the sequences in the file are not of the same length. Again, this can be justified as the raw sequence data obtained from NCBI (accession number SRR4342129) is untrimmed, raw DNA. 
Another statistic of interest is the “Per base sequence quality”, where each base call score was in the green area (Figure 1B), indicating good quality calls. Thus, there is confidence that the correct base calls were made during sequencing. 

**Metagenome Assembly.** Given the raw, DNA material, metagenomes were assembled for the two DNA sequencing paired-end reads, and a quality check was done to both of them with QUAST. Once again, both SRR4342129 and SRR4342133 reported similar statistics, so only the QUAST results from SRR4342129 will be reported. MEGAHit assembles metagenomes by constructing de Bruijn graphs (Li et al. 2015). In the process of metagenome construction, k-mer length of 119 was used, decided by Megahit. The k-mer length effetcs how the metagenome is assembled and in turn, the de Bruijn graph. If k-mer length is too short, the graph will be too connected, making it tangled. Alternatively, a k-mer length that is too high will have longer contigs but may lead to a disconnected graph.  
Statistics of note are N50, which might be a helpful predictor of assembly quality. A low value could signify poor quality DNA, as it signifies a genome assembled from small contigs, and therefore a large number of contigs are required to cover half the assembly. Sample SRR4342129 reported a N50 length of 1388 basepairs, whereas the largest contig length reported is 107401 basepairs (Table 1). To assess the length of N50, looking at the Nx graph can provide insight (Figure 2), where the x-axis represents the value for Nx. Nx is defined similarly to N50 for the given x value. Nx begins high, but then decreases rapidly, quickly approaching 0. This could suggest that the genome is heavily fragmented, and the reported N50 value is too low. 


**Binning.** Given the metagenomes of microbial species, each are binned into different a number of different species with MetaBat. Binning is an alternative to studying different microbial species under a microscope, due to the inability to culture them. Following binning, each bin can be studied as a microbial species by analyzing its genomic data.  
A total of 58 bins were recovered, 26 and 32 for metagenomes SRR4342129 and SRR4342133 respectively. The sum of contigs used in binning is 26,724, compared to a sum 387, 357 contigs from both metagenomes during assembly (Table 2). MetaBat assembles bins by using a reference which was itself assembled using k-mer frequencies. A possible explanation thus, is the contigs themselves were not long enough represent an organism, so they remained unbinned. 
The quality of the bins were assessed and filtered based on their completeness and contamination scores. Completeness assesses to what degree the bin represents a complete genome, and contamination score the degree to which the DNA in the bin comes from an organism outside the one of interest. With that, the five bins of the highest quality were used for the rest of the downstream analysis (Table 3).
 
**Functional Annotation.** For the highest quality bins, Prokka was used to determine what genes are present in each bin. Doing so provides insight to the functional role of each bin in hypoxic marine environments. For each bin, the genes were filtered for count greater than 5 (Tables 4-8). For each bin, the most common gene was “hypothetical protein”, meaning that an open reading frame (ORF) was identified, but there was no sufficient evidence in the database searched to map the ORF to a particular gene. This lack of evidence could indicate the discovery of a novel protein, or perhaps the gene has been discovered by previous researchers, but has not been well documented in the genomic database. 

Comparing the genes in each bin, they share 266 genes. Bin 15 from sample SRR4342129 has 424 unique genes, bin 17 from sample SRR4342133 has 200, bin 2 from sample SRR4342133 has 166, bin 14 from sample SRR4342133 has 99 and bin 15 from sample SRR4342133 has 290. While looking at these numbers alone is not very helpful, it could act as further proof that these are distinct species with different function in hypoxic waters (Figure 3). 

**Differential Gene Expression.** BWA aligned the DNA samples to the RNA reads, and HTSeq counted the frequency of each expressed gene (Figure 4). This can identify the specific roles each bin in hypoxic marine environments. For each bin, the majority of genes were either not aligned, indicating the read is not aligned to the reference genome or contained no feature, meaning the read could not be assigned to a feature.  
Looking at the genes expressed can aid in understanding how well the microbial bins function in low oxygen stress. For example, in bin 17 the gene DnaK chaperone is expressed. This is a heat shock protein that aids in protein folding. Expression of heat shock proteins could mean the species has effective defense mechanisms in times of stress.

**Taxonomic Assignment.** Phylophlan attempted to assign a taxonomy to each of the bins. Out of the 58 bins, 20 were assigned to a taxonomy (Table 9). As for the rest of the bins, they are “close to an SGB not present in the SGB.Jan21 database”. This could signify novel species that have yet to be described. Of the assigned bins, fifteen of the bins were labeled as Proteobacteria, one as Firmicutes, one as Cyanobacteria and four as Actinobacteria.



## Figures and Tables 


![image](https://github.com/malabi3393/genome_analysis/assets/66332965/8a1542d5-7419-4f46-ab92-c756da55dcd9)

**Figure 1.** Statistics reported for SRR4342129 read 1 where A: reported status for each statistic, B: Per base sequence quality graph, C: Per sequence quality score graph, D: Per base sequence content, E: Per sequence GC content, F: Per tile sequence quality, G: Per base N content, H: Sequence length distribution, I: Sequence duplication levels, J: Adapter content



**Table 1.** Summary of metagenome statistics reported by QUAST for sample SRR4342129

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/a0be4fa9-274e-415f-bc4b-097fa97c3c89)



![image](https://github.com/malabi3393/genome_analysis/assets/66332965/6cf6e81a-c26b-4fe6-9d66-1abb5ac08fa7)

**Figure 2.** Nx graph reported by QUAST for sample SRR4342129




**Table 2.** The total number of contigs obtained from binning. The bins are identified first by their number, then with the suffix 133, indicating the bin was assembled from sample SRR4342133, or suffix 129 from sample SRR4342129

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/4b47e808-014d-4da0-bc7f-1cff3000d07e)



**Table 3.** The best quality bins out of the 58 obtained from metagenomes SRR4342129 and SRR4342133. Titled according to the bin number and the metagenome the bin came from. Along with completeness and contamination, the total number of genomes, the mean contig length and the N50 is reported.  

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/87f300ca-2026-4ee4-ab8e-71ad73d28c2f)

**Table 4.** Result of gene annotation for bin 2 from sample SRR4342133

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/ccbbdb97-c27c-4f1c-82dc-90571afbd34b)


**Table 5.** Result of gene annotation for bin 14 from sample SRR4342133

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/edc0f454-9e83-4f5b-83c3-f46eb7a5c291)


**Table 6.** Result of gene annotation for bin 15 from sample SRR4342129

![bin15_129genes](https://github.com/malabi3393/genome_analysis/assets/66332965/5736bfed-6c72-41a7-8c7e-7faebcb15aaa)


**Table 7.** Result of gene annotation for bin 15 from sample SRR4342133

![bin15_133genes](https://github.com/malabi3393/genome_analysis/assets/66332965/a7a8b099-6c1a-4371-ad7d-f9987d67fa1a)


**Table 8.** Result of gene annotation for bin 17 from sample SRR4342133
![bin17_133genes](https://github.com/malabi3393/genome_analysis/assets/66332965/98948ef0-ea76-4443-bdc2-c94278065ec9)

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/f7e77c04-359d-44f9-b217-8d58cbb84b1a)
**Figure 3.** Venn diagram representing the common genes between five bins  

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/108e6e3d-ab9c-4abe-aee3-a485abd108b5)
**Figure 4.** The expressed genes for each bin

**Table 9.** Taxonomic Placement for each bin. 38 bins were omitted, as they were not assigned a taxonomy
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/df344093-c58d-4482-a40c-1897635b0749)


