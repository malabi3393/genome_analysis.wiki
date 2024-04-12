# Genome Analysis Project Plan 
## Table of Contents 
[Introduction](#introduction)

[Workflow](#workflow)

[Data Organization](#dataorg)

### Introduction <a id="introduction"></a>

It is known that many species of bacterioplankton inhabit nGOM, but little is known of their taxonomy and the genes that are expressed by these organisms. Insight into this can determine the metabolic process that contribute to the low dissolved oxygen of these waters. 

### Workflow <a id="workflow"></a>
![project_wrkflow drawio](https://github.com/malabi3393/genome_analysis/assets/66332965/3eeb8f32-d93c-4063-aeff-dd71a790c49f)

[project_wrkflow.drawio.pdf](https://github.com/malabi3393/genome_analysis/files/14960756/project_wrkflow.drawio.pdf)


<centre> **Figure 1.** Diagram Representing the workflow. The program required, the estimated time frame and projected due date is included for each node in the flowchart</centre>

### 1. Read quality control 
Check the quality of the short paired Illumina reads. Done using FastQC. 

Estimated time: 15 minutes 

Due: April 4, 2024 

### 2. DNA Assembly 

Assemble the DNA metagenome using Megahit. 

Estimated time: 6 hours 

Due: April 12, 2024

### 3. Assembly Evaluation

Assess the quality of our assembled metagenome with Quast.

Estimated time: 2 hours

Due: April 15, 2024

### 4. Binning

Use Metabat to classify the contigs to different organisms.

Estimated time: 30 minutes 

Due: April 18, 2024

### 5. Binning Evaluation

Assess the quality of our binning using CheckM

Estimated time: 2 hours

Due: April 23, 2024

### 6. Functional Annotation
Use Prokka to discover what genes are in the genomes of the organisms

Estimated time: 1 hour 

Due: April 23, 2024

### 7. Mapping of RNA to each bin 

Use BWA to map the RNA reads to each bin to check for expression of genes

Estimated time: 6 hours

Due date: April 25, 2024

### 8. RNA read counting

Use HTSeq to analyze the differential expression of genes within and between organisms 

Estimated time: 1 hour

Due date: April 26, 2024


### 9. Phylogenetic placement 

Use Phylophlan to construct a phylogeny tree of the metagenome

Estimated time: 6 hours 

Due: May 1, 2024

### 10. Mapping of unassembled DNA to DNA bins 

Use BWA to map the unassembled raw DNA data to our assembled bins to determine which bins come from which sample. In addition, extract extra data about our mapping using SAMtools

Estimated time: 10 hours

Due: May 4, 2024


### Data Organization <a id="dataorg"></a>
Each step described above will be designated its own directory and named according to the step number. I plan on following the directory structure as shown below:

```
genome_analysis/
│
├── 0_rawdata/
│   └── 3_Thrash_2017/
│      ├── DNA_trimmed/
│      └── RNA_untrimmed/
├── 1_read_quality_control/
│   ├── run_quality_control.sh
│   └── DNA_trimmed_results
├── 2_dna_assembly/
│   └── documentation.md
├── 3_assembly_evaluation/
│   └── documentation.md
├── 4_binning/
│   └── documentation.md
├── 5_binning_evaluation/
│   └── documentation.md
├── 6_functional_annotation/
│   └── documentation.md
├── 7_mapping_rna_bin/
│   └── documentation.md
├── 8_rna_read_count/
│   └── documentation.md
├── 9_phylogenetic_placement/
│   └── documentation.md
├── 10_map_unassembled_dna/
│   └── documentation.md
└── README.md

```
 
