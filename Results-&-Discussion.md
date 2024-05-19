
**Read Quality Control.** A quality check was performed for the raw, unassembled DNA contigs, to ensure that the quality of the sequences is acceptable for further downstream analyses. Figure 1 shows the statistics outputted by FastQC. Of note, Per sequence GC content (Figure 1E) and sequence length distribution  were raised a failure and a warning respectively. Per sequence GC content measures the GC content across the whole length of the sequences in the file, reports a mean, then compares the mean to a modelled normal distribution of GC content. A failure indicates a significant deviation from the modelled mean. According to FastQC documentation “Broader peaks may represent contamination with a different species” (“Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data”). This justifies the failure that arose, given that the sequenced being analyzed comes presumably from a multitude of species. A warning arose for “Sequence length distribution”, as all the sequences in the file are not of the same length. Again, this can be justified as the raw sequence data obtained from NCBI (accession number SRR4342129) is untrimmed, raw DNA. 

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/06e16c0d-02a4-4082-aa39-55cae7f88ed7)
Figure 1. Statistics reported for SRR4342129 read 1 where A: reported status for each statistic, B: Per base sequence quality graph, C: Per sequence quality score graph, D: Per base sequence content, E: Per sequence GC content, F: Per tile sequence quality, G: Per base N content, H: Sequence length distribution, I: Sequence duplication levels, J: Adapter content



## 2. DNA ASSEMBLY
For both metagenome samples, a 


## Figures and Tables 
<!-- GENERAL STATS -->
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/a8407bfd-d736-45bd-b71a-8317bec56f10)

<!-- PER BASE SEQ QUAL -->

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/2b8c2032-2922-4390-901d-123b544d0992)


<!-- PER TILE SEQ QUAL -->

![image](https://github.com/malabi3393/genome_analysis/assets/66332965/5d5fe627-b954-4b74-b2b0-5881b3873991)

<!-- PER SEQ QUAL -->


![Screen Shot 2024-05-16 at 6 35 48 PM](https://github.com/malabi3393/genome_analysis/assets/66332965/5b62bf6b-b94c-44d6-8c48-b8cd5d1ca4dd)

<!-- PER BASE SEQ CONTENT -->
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/84c5a4c4-aebc-4bf4-be57-d72fecd4732c)


<!-- PER SEQ GC CONTENT -->

![Screen Shot 2024-05-16 at 6 37 22 PM](https://github.com/malabi3393/genome_analysis/assets/66332965/c1bdb4e7-5d02-4993-9990-4f651fbbf442)

<!-- PER BASE N CONTENT -->
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/a969b774-983d-4f9d-9c18-02a18ba4a315)


<!--SEQ DIS LENGTH -->
![Screen Shot 2024-05-16 at 6 40 18 PM](https://github.com/malabi3393/genome_analysis/assets/66332965/af7dc6a7-9f45-4279-9494-8bfdbc2884e6)


<!--SEQ DUPLICATION LEVELS -->
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/20fd42d0-0f31-46ef-91cb-8e9f520176da)



<!--OVERREPRESENTED SEQUENCES THERE IS NOW FIGURE BTW -->

<!--ADAPTOR CONTENT  -->
![image](https://github.com/malabi3393/genome_analysis/assets/66332965/3c492f76-a3b7-46b7-8cad-3033cbb0e3e7)
