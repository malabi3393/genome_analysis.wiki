DNA-seq and RNA-seq data were obtained from NCBI with accession numbers SRR4342129 and SRR4342133 for DNA, and SRR4342137 and SRR4342139 for RNA as a “fastq.gz” format.  The genomic data obtained was sequenced using Illumina HiSeq 2000 (Thrash et al. 2017). The DNA was sequenced using a paired-end library, and so there are two files for each DNA sample. The quality of the DNA sequence reads was assessed using FastQC. 

Following the quality check of DNA genomic data, two metagenomes were assembled using MEGAHit and their quality was assessed with QUAST. Binning was done with MetaBat, where the metagenomes were binned together and their quality was assessed with CheckM. Using the statistics generated from CheckM, the bins were sorted and filtered based on their completeness and contamination scores. The five bins of top quality were used for the rest of the analyses going forward.

Prokka was used to determine the genes present in each bin. For each bin, the genes were filtered for ‘count’ greater than five.
The RNA-seq data was mapped to each bin to check for expression of genes. Differential gene expression was done with HTSeq, by counting the RNA reads for each gene. 

Taxonomy for each bin was assigned using Phyloplan, with the database used for mapping found at /proj/uppmax2024-2-7/Genome_Analysis/conda_envs/SGB/phylophlan_database.
