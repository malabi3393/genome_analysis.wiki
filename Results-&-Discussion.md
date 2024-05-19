
**Read Quality Control.** A quality check was performed for the raw, unassembled DNA contigs, to ensure that the quality of the sequences is acceptable for further downstream analyses. Note that two paired, DNA samples were assessed (accession numbers SRR4342129, SRR4342133), meaning a total of four DNA files (two for each sample, one forward and one reverse read). Each quality check reported similar results, so this section will only report the results of SRR4342129 read 1 to avoid redundancy. 

Figure 1 shows the statistics outputted by FastQC. Of note, per sequence GC content (Figure 1E) and sequence length distribution (Figure 1H), rose a failure and a warning respectively. Per sequence GC content measures the GC content across the whole length of the sequences in the file, reports a mean, then compares the mean to a modelled normal distribution of GC content. A failure indicates a significant deviation from the modelled mean. According to FastQC documentation “Broader peaks may represent contamination with a different species” (“Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data”). This justifies the failure that arose, given that the sequenced being analyzed comes presumably from a multitude of species. A warning arose for “Sequence length distribution”, as all the sequences in the file are not of the same length. Again, this can be justified as the raw sequence data obtained from NCBI (accession number SRR4342129) is untrimmed, raw DNA. 

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/06e16c0d-02a4-4082-aa39-55cae7f88ed7)

**Figure 1. Statistics reported for SRR4342129 read 1 where A: reported status for each statistic, B: Per base sequence quality graph, C: Per sequence quality score graph, D: Per base sequence content, E: Per sequence GC content, F: Per tile sequence quality, G: Per base N content, H: Sequence length distribution, I: Sequence duplication levels, J: Adapter content**



## 2. DNA ASSEMBLY
For both metagenome samples, a 


## Figures and Tables 

